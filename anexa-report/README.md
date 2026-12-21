# Anexa report

Read-only security dashboard and CSV files for Google Cloud project **Anexa** (`anexa-487006`).

Google Cloud was not changed. Secret payloads, key material, database data, and bucket object contents were not opened.

## Open the dashboard

Start the local server from the project folder:

```bash
cd /home/devops/Desktop/esp-gcp-cloud
python3 -m http.server 8765 --bind 127.0.0.1
```

Open [http://127.0.0.1:8765/anexa-report/index.html](http://127.0.0.1:8765/anexa-report/index.html).

Use the local server so the dashboard can load the CSV files.

## Files

| File | Purpose |
|---|---|
| `index.html` | Dashboard with sidebar, version dropdown, tables, and export |
| `anexa-v1.csv` | Combined version 1 sheet |
| `anexa-v2.csv` | Combined version 2 sheet |
| `anexa-v3.csv` | Combined version 3 sheet |
| `csv/manifest.json` | Current version and file list |
| `csv/anexa-v3.csv` | Combined file loaded by the dashboard |
| `csv/<service>-v3.csv` | One file per service |
| `csv/security-summary-v3.csv` | Version 3 summary |

Services: `iam`, `service-account`, `cloudrun`, `vm`, `gke`, `firewall`, `ip`, `network`, `loadbalancer`, `storage`, `database`, `secret-manager`, `kms`, `logging`, `api`, `other`.

## How to use the dashboard

1. Pick **Anexa-v1**, **Anexa-v2**, or **Anexa-v3** from the version dropdown.
2. Use the left sidebar to open Overview, Critical, Public exposure, High, Healthy, or a service.
3. Search a table, then export the visible rows or download the CSV.
4. Use **Hide sidebar** when you want a wider table.

## Names and colours

| Name | Meaning | Colour |
|---|---|---|
| Critical | Fix immediately | Red |
| Public exposure | Open to the internet or to `0.0.0.0/0` | Dark red |
| Unexpected access | External Owner or project-wide SSH keys | Red |
| High | Fix soon | Amber |
| Healthy | Check passed | Green |
| Not checked | Could not be verified | Grey |

Public exposure replaced the earlier Backdoor label. The v3 check found no confirmed backdoor.

## Anexa-v3 snapshot

- Resources: 621
- Critical: 28
- Public exposure: 14
- Unexpected access: 3
- High: 109
- Healthy: 377
- Not checked: 5

## CSV columns

`version`, `service`, `resource_type`, `resource_name`, `resource_id`, `region`, `resource_status`, `public_access`, `principal`, `assigned_role`, `risk_level`, `finding`, `evidence`, `recommendation`, `audit_status`

## Next version

The next update is **v4**. Add `anexa-v4.csv` and `csv/<service>-v4.csv`, then set `current` to `v4` in `csv/manifest.json`. Keep v1, v2, and v3.
