# AGENTS.md snippet for projects deployed on Esteio Cloud

Paste the section below into your repository's `AGENTS.md` (or `CLAUDE.md`) and fill in the names. It tells any
coding agent connected to the Esteio MCP server (`https://esteio.cloud/api/mcp`) how this project runs.

---

## Deploy (Esteio Cloud)

This project runs on Esteio Cloud. Use the `esteio` MCP tools; don't use other hosting tools or scripts.

- Workspace: `<workspace>` · Project: `<project>` · Environments: `production`, `staging`
- Services: `api` (GitHub, root `apps/api`), `web` (GitHub, root `apps/web`), `postgres` (database)
- The app listens on `0.0.0.0:$PORT`. Database: `DATABASE_URL=${{postgres.DATABASE_URL}}`.

Rules:

1. Call `whoami` first. Work in `staging` unless I say production.
2. A deploy is only done when its deployment is `active`. Follow the deployment id; source builds take 7–10
   minutes. Never say it worked before that.
3. If a tool returns an approval link, show it to me and stop. Don't retry or work around it.
4. Never print secret values or ask me to paste secrets here; I set them in the dashboard. Use `${{…}}`
   references between services.
5. Ask before deleting, stopping or rolling back anything in production.
