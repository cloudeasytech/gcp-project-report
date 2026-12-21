# Aumai report

Read-only security dashboard and CSV files for Google Cloud project **Aumai** (`aumai-496908`).

Google Cloud was not changed. Secret payloads, key material, database data, and bucket object contents were not opened.

## Open the dashboard

```bash
cd /home/devops/Desktop/esp-gcp-cloud
python3 -m http.server 8765 --bind 127.0.0.1
```

Open [http://127.0.0.1:8765/aumai-report/index.html](http://127.0.0.1:8765/aumai-report/index.html).

## Files

- `index.html` — dashboard
- `aumai-v1.csv` — combined version 1 sheet
- `csv/aumai-v1.csv` — combined file loaded by the dashboard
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

## Next version

Add `aumai-v2.csv` and `csv/<service>-v2.csv`, then set `current` to `v2` in `csv/manifest.json`. Keep `v1`.
