# Troubleshooting

## Find the symptom

| Symptom | Check | Fix |
| --- | --- | --- |
| Cannot read one by one | Viewing raw JSON? | Open /read/1.1#browse and use Next |
| Escaped newline characters | Displaying raw JSON? | Parse JSON; render text.lines_ta separately |
| Daily data.text undefined | Daily wraps its verse | Use data.verse.text |
| Random has no direct text field | Random always returns an array | Use data[0].text |
| Export has no data field | Different response shape | Read records for JSON; parse each NDJSON line |
| API returns 400 | Invalid input or parameter | Read error.message and parameter table |
| API returns 401 | API_KEY is set | Send x-api-key with configured key |
| Specific verse returns 404 | Number may be unavailable | Check chapter verse_numbers |
| Random returns 404 | count exceeds candidate pool | Reduce count or broaden filters |
| Reviewed filter has no results | No matching records | Omit review or select matching status |
| Search has no matches | Keyword search lacks synonyms | Try simpler words or match=any |
| URL does not open | Missing slash before /api | Use .vercel.app/api |
| Browser fails but curl works | CORS origin mismatch | Configure exact origin in CORS_ORIGINS |
| 304 fails JSON parsing | No response body | Reuse stored body |
| Build fails | Dataset validation fails | Correct the first failing assertion |
| Local server cannot start | Occupied port or wrong runtime | Use Node 24 and available PORT |

## Read an error response

```json
{"error":{"code":"INVALID_PARAMETER","message":"limit must be an integer from 1 to 100.","request_id":"…"}}
```

Use HTTP status and message together. Provide request ID for unexpected failures. Website 404s use HTML; do not parse arbitrary missing page responses as JSON.

## Reproduce with a simple request

```sh
curl -i 'https://chanakya-neeti-api.vercel.app/api/v1/verses/10.15'
curl -i 'https://chanakya-neeti-api.vercel.app/health'
```

Then add filters one at a time. Never include a private key in public screenshots, issue descriptions or logs.

## Reporting a bug

Provide endpoint without secrets, HTTP status, error code/message, request ID, expected behavior and steps. For layout issues, include device size and screenshot. For content corrections, include verse ID and proposed correction.

Next: [FAQ](https://github.com/961222243021-sudo/chanakya-neeti-api/wiki/FAQ) or [API Reference](https://github.com/961222243021-sudo/chanakya-neeti-api/wiki/API-Reference).

---

[Wiki Home](https://github.com/961222243021-sudo/chanakya-neeti-api/wiki/Home) · Developed by **Shyam** · © 2026 Shyam. All rights reserved.
