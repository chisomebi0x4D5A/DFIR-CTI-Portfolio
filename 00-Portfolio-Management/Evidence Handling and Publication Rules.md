# Evidence Handling and Publication Rules

| Class | Examples | Location | Public GitHub? |
|---|---|---|---|
| Original evidence | VMEM, E01, raw disk, PCAP, malware | Controlled storage outside vault | No |
| Working copy | Duplicated forensic image | Controlled storage outside vault | No |
| Raw tool output | Full plugin output, extracted artifacts | Local case workspace; sanitize before any publication | Normally no |
| Working analysis | Notes and hypotheses | Obsidian vault | After review |
| Validated finding | Referenced, defensible conclusion | Obsidian vault | After sanitization |
| Public report | Redacted technical report | Obsidian vault | Yes |

## Rules
1. Preserve originals; examine working copies.
2. Record provenance, acquisition details, size, hashes, and storage references.
3. Distinguish an intake hash from an independently published reference hash.
4. Preserve raw outputs unchanged and record exact commands and tool versions.
5. Keep sensitive local paths out of public notes.
6. Review usernames, hostnames, IPs, domains, tokens, personal data, and organization details.
7. Review every staged file and diff before committing.

## Publication checklist
- [ ] No evidence images or malware samples.
- [ ] No credentials, personal data, or sensitive identifiers.
- [ ] Raw output is reviewed and sanitized.
- [ ] Findings are supported by referenced observations.
- [ ] Attribution and confidence are qualified.
- [ ] Staged changes inspected.
