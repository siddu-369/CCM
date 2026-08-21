# CCM
CTM to SNOW integration v1


# Control-M ⇄ ServiceNow Integration — Complete Implementation Plan

**Goal:** When a Control-M job fails, automatically create a ServiceNow incident, and write the resulting incident number back into the Control-M alert's **Notes**, so anyone looking at the Alerts pane in CCM/EM sees the ticket number right there.

**Verdict: Yes, fully doable.** This is a well-established NOC automation pattern. No custom Control-M plugin or ServiceNow app is required — just one script sitting between the two systems, talking to both over their existing APIs.

---

## 1. Architecture Overview

```
 ┌────────────────┐   job fails    ┌──────────────────────┐
 │  Control-M Job  │ ─────────────▶│  Alert generated in   │
 │   (any job)     │                │  Control-M/EM (CCM)   │
 └────────────────┘                └───────────┬───────────┘
                                                 │ SendAlarmToScript
                                                 │ (fires for EVERY alert,
                                                 │  env-wide, no per-job setup)
                                                 ▼
                                    ┌─────────────────────────┐
                                    │   ctm_snow_alert.py      │
                                    │   (your middleware)      │
                                    │  1. Parse alert params   │
                                    │  2. Filter (only real    │
                                    │     job failures)        │
                                    │  3. Dedup check           │
                                    │  4. Map severity→priority │
                                    │  5. Create ServiceNow    │
                                    │     incident (REST)      │
                                    │  6. Write INC# back to   │
                                    │     Control-M alert note │
                                    │     via AAPI              │
                                    │  7. (optional) xMatters  │
                                    └───────────┬───────────────┘
                                                 │
                        ┌────────────────────────┼───────────────────────┐
                        ▼                                                ▼
              ┌───────────────────┐                          ┌────────────────────┐
              │   ServiceNow       │                          │  Control-M Automation│
              │ POST /api/now/     │                          │  API (AAPI)           │
              │ table/incident     │                          │  run alerts::update   │
              │ → returns INC#     │                          │  → writes INC# into   │
              └───────────────────┘                          │    alert's Notes field │
                                                                └────────────────────┘
```

Two separate API calls happen inside your one script:
1. **Outbound to ServiceNow** — Table API, creates the incident.
2. **Outbound to Control-M itself** — Automation API (AAPI), updates the *same alert that triggered the script* with a note containing the new incident number.

---

## 2. Is "alert notes" really achievable? Yes — here's how

Control-M/EM alerts have a **Notes/comment field** visible in the Alerts pane. Control-M Automation API exposes an `alerts::update` command that lets you set **comments and urgency on an existing alert** via a REST call, authenticated with a token. So the flow is:

1. Alert fires → your script receives the **Alert ID** as one of the parameters Control-M passes it.
2. Script creates the ServiceNow incident → gets back `number` (e.g. `INC0012345`) and `sys_id`.
3. Script calls Control-M AAPI: `POST {endpoint}/run/alerts/{alertId}/update` with a body containing a comment like `"ServiceNow: INC0012345 created"`.
4. Anyone viewing that alert in CCM/EM now sees the incident number in the Notes column — no manual cross-referencing needed.

This is the same mechanism BMC's own docs describe for updating "basic alert properties, including urgency and associated comments" via AAPI.

---

## 3. Trigger Mechanism: `SendAlarmToScript` (env-wide, matches your goal)

This is the global parameter you already identified — good call, it's the right one for what you want (coverage without per-job config).

**Where it lives:** CCM → select the **Control-M/EM** component → **System Parameters** → **Advanced** tab → filter for `SendAlarmToScript` and `SendSnmp`.

**Setup steps:**
1. Open CCM (Control-M Configuration Manager).
2. Components tree → click **Control-M/EM**.
3. Home tab → Definitions group → **System Parameters**.
4. Click **Advanced**.
5. Filter/search for `SendSnmp`. Set value to `1` (script-only mode, no actual SNMP trap needed unless you also want one).
6. Filter/search for `SendAlarmToScript`. Set its value to the **full path** of your script, e.g.:
   ```
   /home/ctmuser/scripts/ctm_snow_alert.py
   ```
   (If it needs an interpreter, point this at a wrapper shell script that calls `python3 ctm_snow_alert.py "$@"`, since this parameter expects an executable.)
7. Save.
8. **Restart the EM Gateway** for the change to take effect — this is required, the parameter isn't hot-reloaded.
9. Optional but useful for later note-writing: check `SendAlertNotesSnmp` if you want alert Notes content included whenever alerts are forwarded.

**What the script receives:** Control-M invokes your script with alert details as command-line arguments/environment variables (exact positional order depends on your Control-M version — the cheap way to find out is to have your script log `sys.argv` and `os.environ` to a file the first time a real alert fires, or force a test job failure and inspect the output). Typically included: alert ID, job name, order ID, table/folder name, severity, message text, host/node, application, sub-application.

**Important scoping note:** `SendAlarmToScript` fires for *all* alerts EM-wide — not just job failures (agent-down, data-center-disconnect, etc. also generate alerts). Your script must filter these out (Step 5.2 below) or you'll flood ServiceNow with irrelevant incidents.

---

## 4. ServiceNow Side Setup

### 4.1 Create a dedicated integration user
Don't reuse a personal account. In ServiceNow:
1. **User Administration → Users → New**.
2. Create e.g. `svc_controlm_integration`.
3. Assign roles: `itil` (minimum needed to create/update incidents) — ask your ServiceNow admin if a more restricted custom role exists at your org; many orgs require this for integration accounts.
4. Set a strong password, or better, set up **OAuth 2.0** (client credentials) if your org supports it — avoids a static password sitting in a config file.

### 4.2 Know your instance's Table API endpoint
```
https://<your-instance>.service-now.com/api/now/table/incident
```

### 4.3 Test manually first (before writing any code)
```bash
curl -u svc_controlm_integration:PASSWORD \
  -H "Content-Type: application/json" -H "Accept: application/json" \
  -X POST "https://<your-instance>.service-now.com/api/now/table/incident" \
  -d '{
        "short_description": "Control-M Job Failure: TEST_JOB",
        "description": "Test incident from ctm_snow_alert.py setup",
        "urgency": "2",
        "impact": "2",
        "category": "software",
        "correlation_id": "TEST-CTM-0001"
      }'
```
If this returns a JSON body with `result.number` = something like `INC0012345`, your ServiceNow side is ready.

### 4.4 Field mapping you'll want in the script
| Control-M data | ServiceNow field | Notes |
|---|---|---|
| Job name + order ID | `short_description` | Keep under ~160 chars |
| Full alert message, job, table, node, time | `description` | Full context for the NOC/on-call engineer |
| CTM severity (R=Regular, U=Urgent, V=Very Urgent) | `urgency` / `impact` → derived `priority` | See mapping table below |
| `alertId` (unique) | `correlation_id` | **This is your dedup key** — see Section 5 |
| Fixed value | `category` = `"software"` / `"batch"` (whatever your org uses) | |
| Fixed value | `assignment_group` = your NOC/batch ops group | Ask ServiceNow admin for exact group name |

**Severity → Priority mapping (example, adjust to your org's matrix):**
| Control-M Severity | ServiceNow Urgency | ServiceNow Impact | Resulting Priority |
|---|---|---|---|
| Very Urgent (V) | 1 - High | 1 - High | 1 - Critical |
| Urgent (U) | 2 - Medium | 2 - Medium | 2 - High |
| Regular (R) | 3 - Low | 3 - Low | 4 - Low |

---

## 5. The Script: `ctm_snow_alert.py`

### 5.1 Config — never hardcode credentials in the script
Use a separate config file or environment variables, e.g. `/home/ctmuser/scripts/config.ini` with restricted file permissions (`chmod 600`):
```ini
[servicenow]
instance_url = https://<your-instance>.service-now.com
user = svc_controlm_integration
password = <use env var or vault instead of plaintext if possible>
assignment_group = NOC-BatchOps

[controlm]
aapi_endpoint = https://<controlm-host>:8443/automation-api
aapi_token = <token>

[xmatters]
webhook_url = <if using>
```

### 5.2 Core logic flow
```python
#!/usr/bin/env python3
"""
ctm_snow_alert.py
Triggered by Control-M/EM via SendAlarmToScript for every alert.
Filters for job-failure alerts, creates a ServiceNow incident,
writes the incident number back into the Control-M alert note.
"""
import sys, os, json, logging, configparser
import requests

logging.basicConfig(filename='/home/ctmuser/scripts/ctm_snow_alert.log',
                     level=logging.INFO,
                     format='%(asctime)s %(levelname)s %(message)s')

def parse_alert_args():
    """
    Control-M passes alert data as CLI args / env vars.
    First real run: log sys.argv + os.environ, inspect the log,
    then adjust this parser to match your actual Control-M version's format.
    """
    raw = " ".join(sys.argv[1:])
    logging.info(f"RAW ALERT ARGS: {raw}")
    # Placeholder structure — replace with real parsing once you've seen live output
    return {
        "alert_id": os.environ.get("ALERT_ID", ""),
        "job_name": os.environ.get("JOBNAME", ""),
        "order_id": os.environ.get("ODATE", ""),
        "severity": os.environ.get("SEVERITY", "R"),
        "message": os.environ.get("MESSAGE", raw),
        "table_name": os.environ.get("TABLE_NAME", ""),
        "node_id": os.environ.get("NODEID", ""),
    }

def is_job_failure(alert):
    """Filter out non-job alerts (agent down, DC disconnect, etc.)."""
    msg = alert["message"].lower()
    return "ended not ok" in msg or "job failed" in msg or alert.get("job_name")

def already_has_incident(alert, config):
    """
    Dedup check — prevents duplicate incidents if Control-M
    re-fires the same alert (retries, ack loops, etc).
    Query ServiceNow for an existing open incident with this correlation_id.
    """
    url = f"{config['servicenow']['instance_url']}/api/now/table/incident"
    params = {"sysparm_query": f"correlation_id={alert['alert_id']}^active=true",
              "sysparm_limit": 1}
    r = requests.get(url, params=params,
                      auth=(config['servicenow']['user'], config['servicenow']['password']),
                      headers={"Accept": "application/json"})
    r.raise_for_status()
    results = r.json().get("result", [])
    return results[0]["number"] if results else None

def map_severity(sev):
    return {"V": ("1", "1"), "U": ("2", "2"), "R": ("3", "3")}.get(sev, ("3", "3"))

def create_incident(alert, config):
    urgency, impact = map_severity(alert["severity"])
    payload = {
        "short_description": f"Control-M Job Failure: {alert['job_name']}",
        "description": (f"Job: {alert['job_name']}\nOrder ID: {alert['order_id']}\n"
                         f"Table: {alert['table_name']}\nNode: {alert['node_id']}\n"
                         f"Message: {alert['message']}"),
        "urgency": urgency,
        "impact": impact,
        "category": "software",
        "assignment_group": config['servicenow']['assignment_group'],
        "correlation_id": alert["alert_id"],
    }
    url = f"{config['servicenow']['instance_url']}/api/now/table/incident"
    r = requests.post(url, json=payload,
                       auth=(config['servicenow']['user'], config['servicenow']['password']),
                       headers={"Content-Type": "application/json", "Accept": "application/json"})
    r.raise_for_status()
    return r.json()["result"]["number"]

def write_note_to_controlm(alert, incident_number, config):
    """Writes the ServiceNow incident number back into the Control-M alert's Notes."""
    url = f"{config['controlm']['aapi_endpoint']}/run/alerts/{alert['alert_id']}/update"
    headers = {"x-api-key": config['controlm']['aapi_token'],
               "Content-Type": "application/json"}
    body = {"comment": f"ServiceNow incident created: {incident_number}"}
    r = requests.post(url, json=body, headers=headers, verify=False)
    r.raise_for_status()
    logging.info(f"Alert {alert['alert_id']} updated with note: {incident_number}")

def main():
    config = configparser.ConfigParser()
    config.read('/home/ctmuser/scripts/config.ini')

    alert = parse_alert_args()
    logging.info(f"Parsed alert: {alert}")

    if not is_job_failure(alert):
        logging.info("Not a job failure alert — skipping.")
        return

    existing = already_has_incident(alert, config)
    if existing:
        logging.info(f"Duplicate suppressed — existing incident {existing}")
        return

    incident_number = create_incident(alert, config)
    logging.info(f"Created ServiceNow incident: {incident_number}")

    write_note_to_controlm(alert, incident_number, config)

    # Optional: xMatters notification with the incident number
    # notify_xmatters(alert, incident_number, config)

if __name__ == "__main__":
    main()
```

**Note on the parsing function:** the exact argument/env-var names Control-M passes differ by version. Don't guess-and-ship — do a controlled test first (Section 6) and log the raw output before finalizing `parse_alert_args()`.

---

## 6. End-to-End Testing Plan

Do this in a **test/dev Control-M environment** if you have one — not production, on your first pass.

1. **Wrapper script sanity check:** Before wiring it to Control-M, run `ctm_snow_alert.py` manually with fake args to confirm it can reach ServiceNow and create a test incident.
2. **Capture real alert format:** Set `SendAlarmToScript` to point at a tiny logging-only script first (`echo "$@" > /tmp/ctm_alert_dump.txt`; also dump `env`). Force a job to fail. Inspect `/tmp/ctm_alert_dump.txt` to see the real argument/env format for your Control-M version.
3. **Update `parse_alert_args()`** to match what you actually saw.
4. **Swap in the real script**, force another test job failure.
5. **Verify:**
   - Incident appears in ServiceNow with correct fields.
   - Alert in CCM/EM Alerts pane shows the incident number in Notes.
   - Trigger the *same* failure again (or re-fire the alert) → confirm no duplicate incident is created (dedup working).
6. **Check the log file** (`ctm_snow_alert.log`) for errors on every run.
7. **Load/volume test:** if many jobs fail at once (e.g. an upstream outage), make sure the script doesn't choke — add a timeout and retry-with-backoff around both HTTP calls, and don't let one alert's failure block the next.

---

## 7. Operational Hardening (do these before going live env-wide)

- **Credentials:** move ServiceNow password and AAPI token out of the plaintext `config.ini` into environment variables sourced from a restricted file, or a secrets manager if your org has one. `chmod 600` at minimum either way.
- **Timeouts:** add `timeout=10` to every `requests` call — a hung ServiceNow instance shouldn't hang Control-M's alert pipeline.
- **Retry logic:** wrap the two HTTP calls in a simple retry (e.g. 3 attempts, exponential backoff) for transient network errors.
- **Non-blocking:** since `SendAlarmToScript` runs synchronously per alert, keep the script fast; if ServiceNow is slow, consider a lightweight queue (even just append-to-file + a separate poller) rather than making every Control-M alert wait on a live HTTP round trip.
- **Alerting on the alerting script:** if `ctm_snow_alert.py` itself throws an unhandled exception, log it clearly and consider a fallback notification (e.g. direct xMatters/email) so a broken integration doesn't become a silent failure.
- **Rate/volume filter:** decide up front which severities actually warrant an incident (you likely don't want every "Regular" informational alert opening a ticket) — filter this in `is_job_failure`/severity check before calling ServiceNow.

---

## 8. Summary Checklist

- [ ] ServiceNow integration user created with `itil` role
- [ ] Manual curl test to ServiceNow succeeds
- [ ] Control-M AAPI token generated and tested with a manual `alerts::update` curl call
- [ ] `SendSnmp` = 1, `SendAlarmToScript` = path to script, in CCM Advanced params
- [ ] EM Gateway restarted after param change
- [ ] Raw alert format captured and `parse_alert_args()` updated to match
- [ ] Filtering logic confirmed to skip non-job-failure alerts
- [ ] Dedup logic tested (re-fire same alert → no duplicate incident)
- [ ] Incident number confirmed visible in Control-M alert Notes
- [ ] Credentials moved out of plaintext, timeouts/retries added
- [ ] (Optional) xMatters notification wired in
