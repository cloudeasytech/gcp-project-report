# Anannta report

Read-only security dashboard and CSV files for Google Cloud project **Anannta** (`theta-webbing-484912-u9`).

Google Cloud was not changed. Secret payloads, key material, database data, and bucket object contents were not opened.

## Open the dashboard

```bash
cd /home/devops/Desktop/esp-gcp-cloud
python3 -m http.server 8765 --bind 127.0.0.1
```

Open [http://127.0.0.1:8765/index.html](http://127.0.0.1:8765/index.html) and click the Anannta box, or open [http://127.0.0.1:8765/anannta-report/index.html](http://127.0.0.1:8765/anannta-report/index.html).

## Files

- `index.html` — dashboard
- `anannta-v1.csv` — combined version 1 sheet
- `csv/anannta-v1.csv` — combined file loaded by the dashboard
- `csv/<service>-v1.csv` — one file per service
- `csv/security-summary-v1.csv` — critical summary
- `csv/manifest.json` — current version `v1`, next version `v2`

## Names and colours

| Name | Colour |
|---|---|
| Critical | Red |
| Public exposure | Dark red |
| Unexpected access | Red |
| High | Amber |
| Healthy | Green |

## Current version: Anannta-v1

| Item | Count |
|---|---|
| Resources | 287 |
| Critical | 8 |
| Public exposure | 3 |
| Unexpected access | 2 |
| High | 40 |
| Healthy | 159 |
| Not checked | 14 |

Project number: `107942189179`  
Organization: `1094872594242`

## Next version

Add `anannta-v2.csv` and `csv/<service>-v2.csv`, then set `current` to `v2` in `csv/manifest.json`. Keep `v1`.
