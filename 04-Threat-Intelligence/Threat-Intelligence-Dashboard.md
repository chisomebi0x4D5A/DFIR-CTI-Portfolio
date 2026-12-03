---
type: dashboard
---
# Threat Intelligence Dashboard
```dataview
TABLE intelligence_type, confidence, status, updated
FROM "04-Threat-Intelligence"
WHERE type = "intelligence-product"
SORT updated DESC
```
```dataview
TABLE case_id, indicator_type, confidence, status
FROM "04-Threat-Intelligence"
WHERE type = "ioc"
SORT file.name ASC
```
