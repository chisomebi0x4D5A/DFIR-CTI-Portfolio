---
type: dashboard
---
# Detection Engineering Dashboard
```dataview
TABLE platform, language, detection_status, data_source, updated
FROM "05-Detection-Engineering"
WHERE type = "detection"
SORT updated DESC
```
