---
type: dashboard
---
# DFIR & CTI Portfolio Dashboard

## Portfolio areas
- [[Portfolio-Overview]]
- [[Case Register]]
- [[Evidence Handling and Publication Rules]]
- [[GitHub-Publishing-Workflow]]

## Active cases
```dataview
TABLE case_id, case_name, area, status, updated
FROM "01-Memory-Forensics" OR "02-Disk-Forensics" OR "03-Integrated-DFIR-Investigations"
WHERE type = "case" AND status != "archived"
SORT updated DESC
```

## Findings requiring review
```dataview
TABLE case_id, finding_id, confidence, status
FROM "01-Memory-Forensics" OR "02-Disk-Forensics" OR "03-Integrated-DFIR-Investigations"
WHERE type = "finding" AND status != "validated"
SORT file.name ASC
```

## Intelligence products
```dataview
TABLE intelligence_type, confidence, status, updated
FROM "04-Threat-Intelligence"
WHERE type = "intelligence-product"
SORT updated DESC
```

## Detection content
```dataview
TABLE platform, detection_status, data_source, updated
FROM "05-Detection-Engineering"
WHERE type = "detection"
SORT updated DESC
```
