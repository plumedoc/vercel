# Configuration: vercel.json and the .vercel directory

## `vercel.json`

Project configuration at the repo root, read at build and deploy time: `redirects`,
`rewrites`, `headers`, `cleanUrls`, `trailingSlash`, `functions` (memory/duration),
`regions`, `crons`, and more. Override the path with `-A, --local-config <file>`.

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "redirects": [{ "source": "/old", "destination": "/new", "permanent": true }],
  "functions": { "api/*.ts": { "memory": 1024, "maxDuration": 30 } }
}
```

## The `.vercel` directory

Created by `vercel link` / first deploy; keep it git-ignored (the CLI adds it):

- `.vercel/project.json` — the link: `orgId` + `projectId`.
- `.vercel/output` — the Build Output API artifact produced by `vercel build`, uploaded
  by `vercel deploy --prebuilt`.
- `.vercel/README.txt` — a description of the directory.

In CI, don't commit the link — set `VERCEL_ORG_ID` and `VERCEL_PROJECT_ID` (the values
from `project.json`) instead.
