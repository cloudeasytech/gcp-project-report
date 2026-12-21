# GCP security reports

Read-only security and infrastructure reports for:

- **Anexa** (`anexa-487006`) in `anexa-report/`
- **Aumai** (`aumai-496908`) in `aumai-report/`
- **Stepmint** (`stepmint-485118`) in `stepmint-report/`
- **Anannta** (`theta-webbing-484912-u9`) in `anannta-report/`

Google Cloud was not changed during these audits. Secret payloads, key material, database data, and bucket object contents were not opened.

## Open the dashboard

From this folder, start a local web server:

```bash
cd /home/devops/Desktop/esp-gcp-cloud
python3 -m http.server 8765 --bind 127.0.0.1
```

Then open:

- [http://127.0.0.1:8765/index.html](http://127.0.0.1:8765/index.html) to choose a project
- [http://127.0.0.1:8765/anexa-report/index.html](http://127.0.0.1:8765/anexa-report/index.html) for Anexa
- [http://127.0.0.1:8765/aumai-report/index.html](http://127.0.0.1:8765/aumai-report/index.html) for Aumai
- [http://127.0.0.1:8765/stepmint-report/index.html](http://127.0.0.1:8765/stepmint-report/index.html) for Stepmint
- [http://127.0.0.1:8765/anannta-report/index.html](http://127.0.0.1:8765/anannta-report/index.html) for Anannta

Open the page through the local server. Opening `index.html` as a file will not load the CSV data.

The rest of this file describes the Anexa report. Aumai files follow the same pattern with `aumai-v1.csv`.

## Folder layout

```text
esp-gcp-cloud/
  index.html                 Redirects to the dashboard
  README.md                  This file
  anexa-report/
    index.html               Security dashboard
    README.md                Report guide
    anexa-v1.csv             Combined sheet for version 1
    anexa-v2.csv             Combined sheet for version 2
    anexa-v3.csv             Combined sheet for version 3
    csv/
      manifest.json          Current version and file list
      anexa-v1.csv
      anexa-v2.csv
      anexa-v3.csv
      iam-v3.csv
      service-account-v3.csv
      cloudrun-v3.csv
      vm-v3.csv
      gke-v3.csv
      firewall-v3.csv
      ip-v3.csv
      network-v3.csv
      loadbalancer-v3.csv
      storage-v3.csv
      database-v3.csv
      secret-manager-v3.csv
      kms-v3.csv
      logging-v3.csv
      api-v3.csv
      other-v3.csv
      security-summary-v3.csv
```

Each service has its own CSV. Combined files stay separate by version: `anexa-v1.csv`, `anexa-v2.csv`, `anexa-v3.csv`.

## Dashboard

The left sidebar lists Overview, Critical, Public exposure, High, Healthy, Fix now, every checked service, and CSV files.

- **Version** dropdown switches between Anexa-v1, Anexa-v2, and Anexa-v3.
- **Hide sidebar** collapses the left bar.
- Tables show service resources with risk, current state, finding, and how to fix.
- **Export this table** downloads the rows on screen.
- **Download** links save the matching CSV file.

## Risk names and colours

| Name | Meaning | Colour |
|---|---|---|
| Critical | Fix immediately | Red |
| Public exposure | Reachable from the internet, or open to `0.0.0.0/0` | Dark red |
| Unexpected access | External Owner, or project-wide SSH keys | Red |
| High | Fix soon | Amber |
| Medium | Review | Light orange |
| Healthy | Check passed | Green |
| Not checked | Access or API was missing, so the item was left unverified | Grey |

Public exposure is the name used for open access paths such as SSH, RDP, public Cloud Run, the GKE endpoint, and Cloud SQL authorized networks. Unexpected access covers `user:developer@mrmint.io` as Project Owner and the large set of project SSH keys. The v3 read-only check found no confirmed backdoor.

## Current version: Anexa-v3

| Item | Count |
|---|---|
| Resources | 621 |
| Critical | 28 |
| Public exposure | 14 |
| Unexpected access | 3 |
| High | 109 |
| Medium | 60 |
| Healthy | 377 |
| Not checked | 5 |

Project number: `194638609525`  
Organization: `1094872594242`

## CSV columns

`version`, `service`, `resource_type`, `resource_name`, `resource_id`, `region`, `resource_status`, `public_access`, `principal`, `assigned_role`, `risk_level`, `finding`, `evidence`, `recommendation`, `audit_status`

`audit_status` values used in the report:

- `PASS` — healthy
- `FAIL` — action required
- `REVIEW` — needs a decision
- `NOT_CHECKED` — not verified

## Services covered

IAM, service accounts, Cloud Run, VM, GKE, firewall, IP, network, load balancer, storage, Cloud SQL, Secret Manager, KMS, logging, APIs, and other project checks.

## Not checked in v3

These stayed `NOT_CHECKED` because permission or the API was missing. APIs were not enabled.

- Organization IAM
- Security Command Center
- Cloud Asset Inventory
- Essential Contacts
- Cloud Functions, where the API was unavailable

## Next update

The next report version is **v4**. Keep the same pattern:

- `anexa-report/anexa-v4.csv`
- `anexa-report/csv/anexa-v4.csv`
- `anexa-report/csv/<service>-v4.csv`
- update `anexa-report/csv/manifest.json` so `current` is `v4`

Keep earlier versions. Add the new version beside them.

## Rules for this report

- Read only. Do not change Google Cloud from this review.
- Do not open secret values, private keys, database rows, or bucket objects.
- Mark missing access as `NOT_CHECKED`.
- Mark a backdoor only when the evidence confirms it.
