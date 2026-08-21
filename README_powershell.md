# Control-M ⇄ ServiceNow Integration — Beginner's Guide (PowerShell Edition)

**Goal:** When a Control-M job fails, automatically create a ServiceNow incident, and write the resulting incident number back into the Control-M alert's Notes.

**No Python needed.** Everything here uses PowerShell, which ships built-in on every Windows Server (the kind Control-M/EM typically runs on) — nothing to install for the basics.

---

## Part 1 — The Big Picture (read this before touching anything)

Three systems, three jobs:

1. **Control-M** — detects the job failed, creates an internal "Alert" record, and (once we configure it) launches our script and hands it the details.
2. **Our PowerShell script** — the middleman. Decides if this alert matters, talks to ServiceNow to create a ticket, then talks back to Control-M to record the ticket number.
3. **ServiceNow** — receives a structured request and creates an Incident record, then gives us back an incident number (like `INC0012345`).

```
 Control-M job fails
        │
        ▼
 Alert created in Control-M/EM (visible in Alerts pane)
        │   Control-M launches our script automatically
        │   (this is what "SendAlarmToScript" configures)
        ▼
 ctm_snow_alert.ps1  runs
        │
        ├─ 1. Reads what Control-M told it about the failure
        ├─ 2. Checks: is this actually a job failure worth a ticket?
        ├─ 3. Checks: does a ticket already exist for this? (avoid duplicates)
        ├─ 4. Sends a POST request to ServiceNow → gets back INC number
        └─ 5. Sends a request to Control-M's own API → writes INC number
              into the alert's Notes field
                    │
                    ▼
          NOC engineer looks at Control-M Alerts pane,
          sees "ServiceNow incident: INC0012345" right there.
```

Every step below maps to one line of that diagram. Nothing here is magic — it's two web requests wrapped in some logic.

---

## Part 2 — Do you actually need to install anything?

**Check what you already have.** Open PowerShell on the machine that will run this script (ideally the Control-M/EM server itself, or a server it can reach) and run:

```powershell
$PSVersionTable
```

- If you see a `PSVersion` of **5.1** — that's the version built into Windows Server since 2016/2019. **You have everything you need.** `Invoke-RestMethod` (our HTTP tool) and `ConvertTo-Json`/`ConvertFrom-Json` (our data-format tools) are already part of it.
- If PowerShell isn't there at all (rare, only on stripped-down Linux/Core installs) — you'd install **PowerShell 7**, which is free and cross-platform (works on Windows *and* Linux), from Microsoft. Only do this if `$PSVersionTable` genuinely fails.

That's it — no `pip install`, no package manager, no separate runtime. This is the practical advantage of PowerShell for this specific task on a Windows-hosted Control-M/EM.

---

## Part 3 — ServiceNow Side Setup

### 3.1 Why a dedicated account?
If your script logs in as *you*, then when you change your password, leave the team, or get locked out, the integration silently breaks. A dedicated **service account** belongs to the integration, not to a person.

**Steps:**
1. Ask your ServiceNow admin (or do it yourself if you have access) to create a user, e.g. `svc_controlm_integration`.
2. Assign it the `itil` role — the minimum role that can create/update incidents.
3. Set a password (we'll store this securely, not in plain text — see Part 5.2).

### 3.2 Know your Table API address
Every ServiceNow instance has this pattern:
```
https://<your-instance>.service-now.com/api/now/table/incident
```
This is the "form" your script fills out to create a ticket.

### 3.3 Test it manually before writing any script
This confirms ServiceNow's side works *before* you add Control-M or PowerShell into the mix — isolate the variables.

```powershell
$cred = Get-Credential   # prompts you to type the service account username/password
$pair = "$($cred.UserName):$($cred.GetNetworkCredential().Password)"
$base64 = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes($pair))
$headers = @{ Authorization = "Basic $base64"; Accept = "application/json" }

$body = @{
    short_description = "Control-M Job Failure: TEST_JOB"
    description       = "Manual test incident"
    urgency           = "2"
    impact            = "2"
    category          = "software"
    correlation_id    = "TEST-CTM-0001"
} | ConvertTo-Json

Invoke-RestMethod -Uri "https://<your-instance>.service-now.com/api/now/table/incident" `
    -Method Post -Headers $headers -ContentType "application/json" -Body $body
```

If this prints back a result with a `number` field like `INC0012345` — ServiceNow side is confirmed working. **Do not move to Part 4 until this succeeds.**

### 3.4 Field mapping — why each field exists
| Control-M info | ServiceNow field | Why |
|---|---|---|
| Job name + order ID | `short_description` | The one-line summary NOC sees in the ticket list |
| Full alert message, node, table | `description` | Enough detail that whoever picks up the ticket doesn't need to go dig in Control-M first |
| Severity (R/U/V) | `urgency` + `impact` | ServiceNow derives `priority` from these two — see mapping below |
| Alert ID | `correlation_id` | **This is our dedup key** — how we check "did I already make a ticket for this exact alert?" |

**Severity mapping (adjust to your org's actual priority matrix):**
| Control-M Severity | Urgency | Impact | Resulting Priority |
|---|---|---|---|
| Very Urgent (V) | 1 | 1 | 1 - Critical |
| Urgent (U) | 2 | 2 | 2 - High |
| Regular (R) | 3 | 3 | 4 - Low |

---

## Part 4 — Control-M Side Setup: `SendAlarmToScript`

### 4.1 What this parameter actually does
It's an EM-wide (Enterprise Manager–wide) setting: *"whenever any alert is generated anywhere in this environment, launch this program and pass it the alert's details."* This is why you don't need to configure anything per-job — it's one setting, one time, and it covers every job in the environment.

**Important:** it fires for *every* alert type — job failures, but also things like an agent going offline. We'll filter for job failures specifically inside the script (Part 6), not at this layer.

### 4.2 Steps
1. Open **CCM** (Control-M Configuration Manager).
2. In the Components tree, click **Control-M/EM**.
3. **Home** tab → **Definitions** group → **System Parameters**.
4. Click **Advanced**.
5. Filter for `SendSnmp`. Set it to `1` (this enables the "notify something external" mechanism — value `1` means script-only, no actual SNMP network trap needed).
6. Filter for `SendAlarmToScript`. Set its value to the path of a small **wrapper file** (explained next — not the `.ps1` directly).
7. Save, then **restart the EM Gateway** — this parameter is not hot-reloaded, the change won't take effect until restart.

### 4.3 Why you need a wrapper (`.cmd`) file, not the `.ps1` directly
Windows doesn't treat `.ps1` files as directly "executable" the way `.exe` or `.cmd` files are — this is a security default, not a bug. So `SendAlarmToScript` should point at a tiny `.cmd` file that launches PowerShell for you:

**`C:\ctm_scripts\run_snow_alert.cmd`:**
```bat
@echo off
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\ctm_scripts\ctm_snow_alert.ps1" %*
```

- `-NoProfile` — skips loading your personal PowerShell profile (faster, and avoids picking up unrelated settings).
- `-ExecutionPolicy Bypass` — Windows blocks scripts from running by default; this override applies *only to this one launch*, not system-wide.
- `%*` — forwards whatever arguments Control-M passed to the `.cmd`, straight through to the `.ps1`.

Set `SendAlarmToScript` = `C:\ctm_scripts\run_snow_alert.cmd`

---

## Part 5 — Control-M Automation API (AAPI) Setup — for the write-back step

This is the piece that lets your script tell Control-M "add this note to that alert." It's a separate thing from `SendAlarmToScript` (which is *inbound* to your script) — this is *outbound* from your script back to Control-M.

1. Confirm AAPI is running: from any machine that can reach the EM server,
   ```powershell
   Invoke-RestMethod -Uri "https://<controlm-host>:8443/automation-api/status" -SkipCertificateCheck
   ```
   (Drop `-SkipCertificateCheck` if you're on Windows PowerShell 5.1 — that flag needs PowerShell 7+; for 5.1 use `[Net.ServicePointManager]::ServerCertificateValidationCallback = {$true}` beforehand instead, since AAPI ships with a self-signed cert by default.)
2. Generate an API token — either via the Control-M Web UI (Settings → API Tokens) or via the `authentication token::create` AAPI call. Save this token somewhere secure; it's what proves your script is allowed to update alerts.

---

## Part 6 — The Script: `ctm_snow_alert.ps1`

### 6.1 Why a separate config file for secrets
Never hardcode a password or API token directly in the script. If the script file is ever shared, emailed, or checked into version control, your credentials go with it. Instead:

**`C:\ctm_scripts\config.json`:**
```json
{
  "ServiceNowInstanceUrl": "https://<your-instance>.service-now.com",
  "ServiceNowUser": "svc_controlm_integration",
  "AssignmentGroup": "NOC-BatchOps",
  "ControlMAapiEndpoint": "https://<controlm-host>:8443/automation-api"
}
```
Non-secret settings live here in plain JSON — fine to read normally.

**Secrets** (ServiceNow password, AAPI token) get stored separately using `Export-Clixml`, which uses **Windows Data Protection API (DPAPI)** — this encrypts the file so it can *only* be decrypted by the same Windows user account, on the same machine, that created it. Run this **once**, manually, to set it up:

```powershell
# Run this ONCE, interactively, as the account that will run the scheduled script
$snowCred = Get-Credential -Message "ServiceNow service account"
$snowCred | Export-Clixml -Path "C:\ctm_scripts\snow_cred.xml"

$aapiToken = Read-Host "Paste Control-M AAPI token" -AsSecureString
$aapiToken | Export-Clixml -Path "C:\ctm_scripts\aapi_token.xml"
```

### 6.2 The script itself, with the "why" explained inline

**`C:\ctm_scripts\ctm_snow_alert.ps1`:**
```powershell
<#
    This script is launched automatically by Control-M every time an alert fires
    (via SendAlarmToScript). It:
      1. Reads what Control-M told us about the alert
      2. Filters out anything that isn't a real job failure
      3. Checks ServiceNow for an existing ticket (avoid duplicates)
      4. Creates a ServiceNow incident
      5. Writes the incident number back into the Control-M alert's Notes
#>

param(
    # Control-M passes alert details as arguments. We don't yet know the exact
    # order/format for your specific Control-M version -- Part 7 (Testing) shows
    # you how to capture and confirm this before relying on it.
    [Parameter(ValueFromRemainingArguments = $true)]
    [string[]]$RawArgs
)

$LogFile = "C:\ctm_scripts\ctm_snow_alert.log"
function Write-Log {
    param([string]$Message)
    "$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')  $Message" | Add-Content -Path $LogFile
}

Write-Log "----- Script triggered -----"
Write-Log "Raw arguments received: $($RawArgs -join ' | ')"

# ---------- Load config (non-secret settings) ----------
$config = Get-Content "C:\ctm_scripts\config.json" | ConvertFrom-Json

# ---------- Load secrets (encrypted, per-machine/per-user) ----------
$snowCred  = Import-Clixml -Path "C:\ctm_scripts\snow_cred.xml"
$aapiToken = Import-Clixml -Path "C:\ctm_scripts\aapi_token.xml"
$aapiTokenPlain = [Runtime.InteropServices.Marshal]::PtrToStringAuto(
    [Runtime.InteropServices.Marshal]::SecureStringToBSTR($aapiToken)
)

# Build the ServiceNow Basic Auth header once, reuse it for every SNow call
$pair = "$($snowCred.UserName):$($snowCred.GetNetworkCredential().Password)"
$snowAuthHeader = @{
    Authorization = "Basic $([Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes($pair)))"
    Accept        = "application/json"
}

# ---------- STEP 1: Parse what Control-M told us ----------
# PLACEHOLDER -- update these once you've seen your real Control-M version's
# actual argument format (see Part 7). This is deliberately simple to start.
function Get-AlertInfo {
    param([string[]]$Args)
    return [PSCustomObject]@{
        AlertId   = $Args[0]
        JobName   = $Args[1]
        OrderId   = $Args[2]
        Severity  = $Args[3]   # expect 'R', 'U', or 'V'
        Message   = ($Args[4..($Args.Count - 1)] -join ' ')
    }
}

$alert = Get-AlertInfo -Args $RawArgs
Write-Log "Parsed alert: AlertId=$($alert.AlertId) Job=$($alert.JobName) Severity=$($alert.Severity)"

# ---------- STEP 2: Filter -- is this actually a job failure? ----------
# SendAlarmToScript fires for ALL alerts (agent down, DC disconnect, etc).
# We only want to open tickets for job failures.
if ($alert.Message -notmatch 'ended not ok|job failed' -and -not $alert.JobName) {
    Write-Log "Not a job-failure alert. Skipping."
    return
}

# ---------- STEP 3: Dedup check ----------
# Ask ServiceNow: "is there already an open incident tagged with this alert ID?"
# This stops the same failure from creating five tickets if Control-M re-notifies.
function Find-ExistingIncident {
    param($AlertId)
    $uri = "$($config.ServiceNowInstanceUrl)/api/now/table/incident?sysparm_query=correlation_id=$AlertId^active=true&sysparm_limit=1"
    $result = Invoke-RestMethod -Uri $uri -Headers $snowAuthHeader -Method Get
    if ($result.result.Count -gt 0) { return $result.result[0].number }
    return $null
}

$existing = Find-ExistingIncident -AlertId $alert.AlertId
if ($existing) {
    Write-Log "Duplicate suppressed -- incident $existing already exists for this alert."
    return
}

# ---------- STEP 4: Map severity to ServiceNow urgency/impact ----------
function Get-UrgencyImpact {
    param([string]$Severity)
    switch ($Severity) {
        'V' { return @{ Urgency = '1'; Impact = '1' } }
        'U' { return @{ Urgency = '2'; Impact = '2' } }
        default { return @{ Urgency = '3'; Impact = '3' } }
    }
}
$ui = Get-UrgencyImpact -Severity $alert.Severity

# ---------- STEP 5: Create the ServiceNow incident ----------
function New-SnowIncident {
    param($Alert, $UrgencyImpact)
    $body = @{
        short_description = "Control-M Job Failure: $($Alert.JobName)"
        description       = "Job: $($Alert.JobName)`nOrder ID: $($Alert.OrderId)`nMessage: $($Alert.Message)"
        urgency           = $UrgencyImpact.Urgency
        impact            = $UrgencyImpact.Impact
        category          = "software"
        assignment_group  = $config.AssignmentGroup
        correlation_id    = $Alert.AlertId
    } | ConvertTo-Json

    $uri = "$($config.ServiceNowInstanceUrl)/api/now/table/incident"
    $response = Invoke-RestMethod -Uri $uri -Method Post -Headers $snowAuthHeader `
                    -ContentType "application/json" -Body $body
    return $response.result.number
}

try {
    $incidentNumber = New-SnowIncident -Alert $alert -UrgencyImpact $ui
    Write-Log "Created ServiceNow incident: $incidentNumber"
}
catch {
    Write-Log "ERROR creating ServiceNow incident: $($_.Exception.Message)"
    return
}

# ---------- STEP 6: Write the incident number back into Control-M's alert Notes ----------
function Add-ControlMAlertNote {
    param($AlertId, $IncidentNumber, $Token, $Endpoint)
    $headers = @{ "x-api-key" = $Token; "Content-Type" = "application/json" }
    $body = @{ comment = "ServiceNow incident created: $IncidentNumber" } | ConvertTo-Json
    $uri = "$Endpoint/run/alerts/$AlertId/update"
    Invoke-RestMethod -Uri $uri -Method Post -Headers $headers -Body $body
}

try {
    Add-ControlMAlertNote -AlertId $alert.AlertId -IncidentNumber $incidentNumber `
        -Token $aapiTokenPlain -Endpoint $config.ControlMAapiEndpoint
    Write-Log "Alert $($alert.AlertId) updated with note: $incidentNumber"
}
catch {
    Write-Log "ERROR writing note back to Control-M: $($_.Exception.Message)"
}

Write-Log "----- Script finished -----"
```

Every function above does exactly one job — that's intentional, so when something breaks, the log file tells you *which* step failed, not just "something went wrong."

---

## Part 7 — Testing Plan (do this in order, don't skip ahead)

### 7.1 First: capture the real argument format
Don't trust the placeholder parsing in `Get-AlertInfo` yet — you don't know exactly what Control-M sends until you see it. Temporarily point `SendAlarmToScript` at a tiny logging-only wrapper:

**`C:\ctm_scripts\capture_test.cmd`:**
```bat
@echo off
echo %date% %time% ARGS: %* >> C:\ctm_scripts\capture_test.log
```

1. Set `SendAlarmToScript` to this file, restart the Gateway.
2. Force a test job to fail (or wait for a real failure in a test environment).
3. Open `capture_test.log` and see exactly what arguments Control-M sent, in what order.
4. Go back into `ctm_snow_alert.ps1` and adjust `Get-AlertInfo` to match reality.

### 7.2 Then: test the real script manually
Before wiring it to Control-M, run it by hand with fake data matching what you just captured:
```powershell
powershell.exe -File C:\ctm_scripts\ctm_snow_alert.ps1 "ALERT123" "TEST_JOB" "20260821" "U" "Job ended not ok"
```
Check: did an incident appear in ServiceNow? Check the log file for errors.

### 7.3 Switch `SendAlarmToScript` to the real wrapper
Point it back at `run_snow_alert.cmd` (Part 4.3), restart Gateway, force another real test job failure.

### 7.4 Verify end-to-end
- [ ] Incident appears in ServiceNow with the right fields.
- [ ] Control-M Alerts pane shows the incident number in Notes for that alert.
- [ ] Re-trigger the same failure → confirm **no duplicate** incident is created.
- [ ] Check `ctm_snow_alert.log` — no errors on a clean run.

---

## Part 8 — Before Going Live Environment-Wide

- **Timeouts:** add `-TimeoutSec 15` to every `Invoke-RestMethod` call, so a slow ServiceNow instance can't hang Control-M's alert pipeline.
- **Retry on transient failure:** wrap the two web calls in a simple retry loop (try 3 times with a short pause) for network blips.
- **Least privilege:** the ServiceNow service account should only have `itil`, not admin.
- **Rotate the AAPI token** periodically, and know how to regenerate it if it's ever compromised.
- **Decide which severities actually deserve a ticket** — you likely don't want every low-severity informational alert opening an incident. Tune the filter in Step 2.

---

## Part 9 — Checklist

- [ ] `$PSVersionTable` confirms PowerShell is available (no install needed on most Control-M/EM Windows hosts)
- [ ] ServiceNow service account created with `itil` role
- [ ] Manual `Invoke-RestMethod` test to ServiceNow succeeds (Part 3.3)
- [ ] AAPI status endpoint reachable, API token generated (Part 5)
- [ ] `SendSnmp=1`, `SendAlarmToScript=<path to .cmd wrapper>` set in CCM, Gateway restarted
- [ ] Real alert argument format captured and `Get-AlertInfo` updated to match
- [ ] Script tested manually with real-format sample data
- [ ] End-to-end test: real job failure → incident created → note appears in Control-M
- [ ] Duplicate-prevention tested
- [ ] Credentials stored via `Export-Clixml`, not plaintext
- [ ] Timeouts and basic retry logic added
