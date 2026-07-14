# CI & agent recipes

## Auth and project identity

```bash
export VERCEL_TOKEN=xxxx            # or pass --token on each command
export VERCEL_ORG_ID=team_xxx      # from .vercel/project.json
export VERCEL_PROJECT_ID=prj_xxx
```

- `VERCEL_TOKEN` / `--token` authenticates; `--scope <team>` (or `--team`) selects a team.
- `VERCEL_ORG_ID` + `VERCEL_PROJECT_ID` identify the project without a committed link.
- `--non-interactive` never prompts (default when an agent is detected); `--yes` accepts
  defaults; `-d/--debug` gives verbose diagnostics.

## Prebuilt production deploy

```bash
vercel pull --yes --environment=production --token=$VERCEL_TOKEN
vercel build --prod --token=$VERCEL_TOKEN
vercel deploy --prebuilt --prod --token=$VERCEL_TOKEN
```

## Capture the URL

```bash
URL=$(vercel deploy --prebuilt --prod --token=$VERCEL_TOKEN)
echo "Deployed to $URL"
```

## Non-interactive link (when you don't have the IDs yet)

```bash
vercel link --yes --team <team-id> --project <project-name-or-id> --token=$VERCEL_TOKEN
```

## Hygiene

- Never run `vercel login` in CI.
- Never echo `VERCEL_TOKEN` or pass it where logs capture it.
