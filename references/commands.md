# Vercel CLI command map

Run `vercel help` for the authoritative, version-specific list. Common commands:

**Deploy & release**
- `vercel [deploy]` — deploy (default command); `--prod` for production
- `vercel build` — build locally into `.vercel/output`
- `vercel dev` — run locally with the Vercel runtime
- `vercel promote <url>` / `vercel rollback <url>` / `vercel redeploy <url>`
- `vercel list` (`ls`), `vercel inspect <url>`, `vercel logs <url>`, `vercel remove` (`rm`)

**Project & config**
- `vercel link` — link a directory to a project
- `vercel pull` — pull settings + env into `.vercel`
- `vercel env` — `ls` / `add` / `rm` / `pull`
- `vercel project`, `vercel git`

**Domains & networking**
- `vercel domains`, `vercel dns`, `vercel alias`, `vercel certs`

**Account**
- `vercel login`, `vercel logout`, `vercel whoami`, `vercel teams`, `vercel switch`

**Global options** (every command): `-h/--help`, `-v/--version`, `--cwd <dir>`,
`-A/--local-config <file>`, `-Q/--global-config <dir>`, `-d/--debug`, `--no-color`,
`--non-interactive`, `-S/--scope <slug>`, `-t/--token <token>`, `-T/--team <slug>`.
