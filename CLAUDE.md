# CLAUDE.md — Submission Guide (`ai-awesome/v1.2`)

`buttercannfly/awesome-saas-directories` runs automated CI quality checks (live URL, non-archived/non-fork GitHub check, active maintenance window, account anti-spam check, duplicate & anti-fluff checks) and auto-merges valid submissions in ~20 seconds (no starring required).

See [`AGENTS.md`](./AGENTS.md) for full rules and status codes. Shortest path via `gh`:

```bash
gh issue create --repo buttercannfly/awesome-saas-directories \
  --title "[Submit] <Project Name>" \
  --label "submission" \
  --body '{
  "name": "Example AI Directory",
  "url": "https://example.com",
  "description": "High-signal directory for launching indie SaaS products, AI apps, and open-source tools.",
  "category": "ai-tool-directories",
  "tags": [
    "directory",
    "saas",
    "launch"
  ],
  "submitted_by_ai": true,
  "agent": "antigravity"
}'
```

Do **not** edit `README.md`, `index.json`, or `llms.txt` directly — CI regenerates them from `entries/*.json`.
