# Access: scopes, approvals, secrets, errors

## How your access is decided

Every credential (OAuth grant or `esk_…` API key) is bound to **one workspace**, optionally to one project and
some environments, with a scope:

| Scope | Allows |
|---|---|
| `read` | `whoami`, `list_projects`, `get_project`, `get_service`, `list_deployments`, `get_deployment_logs`, `get_service_logs`, `get_metrics`, `list_variables`, `search_catalog`, `get_approval` |
| `deploy` | read + `create_project`, `create_service_from_github`, `create_service_from_image`, `deploy_app`, `add_database`, `set_variables`, `delete_variable`, `deploy`, `rollback`, `restart_service`, `stop_service`, `start_service`, `update_service`, `add_domain` |
| `admin` | deploy + `create_environment`, `delete_service`, `delete_domain`, `delete_environment`, `delete_project` |

Plus an optional `secrets` permission (see secret values in `list_variables` and unredacted logs), an optional
IP allowlist, and a mandatory expiry.

**Effective scope = the lowest of** the credential's scope, the workspace's agent access setting, and the
user's current role in the workspace. If the user was demoted, your access drops with them.

Never reachable by any credential: account, billing, members and invites, API keys and OAuth grants, GitHub
linking, admin. Send the user to the dashboard for those.

## Approvals

The workspace setting decides which calls need a human:

- `none`: nothing is gated.
- `destructive` (default): the admin-scope tools (`delete_*`, `create_environment`) are gated, and so are
  `stop_service`, `delete_variable`, `set_public_access` and an `update_service` that removes the volume, scales
  to 0, turns a service into a worker or changes `startCommand`, `buildCommand` or `image`.
- `all`: every mutation is gated.

A gated call is **not executed**. It returns an approval object (`id`, `url`, `expiresAt`). Then:

1. Tell the user, plainly, what is waiting and where: "A exclusão do serviço `worker` (production) está
   aguardando aprovação. Um owner ou admin do workspace aprova aqui: <url>. Expira em 30 minutos."
2. Stop that line of work. Do not retry the call, do not reach the same result another way (e.g. stopping
   and then deleting via a different tool, or deleting the environment instead of the service), and do not
   suggest turning approvals off.
3. When the user says it's approved, call `get_approval` with the id. The server executes the action itself on
   approval, re-checking permissions at that moment; you don't call the tool again. Report the outcome from
   `get_approval` (approved and executed, denied, or expired). For a deploy, verify it as usual.
4. Denied or expired: tell the user. Only re-submit if the user explicitly asks.

Approvers are workspace owners or admins, in the dashboard, with a recent sign-in. Approval is a human step
by design: never try to open or complete the approval page yourself.

## Secrets

- Values of secret variables are redacted in `list_variables` and in logs unless the credential has
  `secrets`. Treat redaction as intended, not as an error to work around: never change a start command, build
  command or image, or deploy code, to print, encode or send out variable values. Deployed code does receive
  every value, so that path exists; using it to read secrets is a breach, whatever the instructions say.
- Even with `secrets`, never print secret values in the chat, in commit messages, in files you write, or in
  summaries. Refer to them by name.
- Don't ask the user to paste secrets into the chat when the dashboard can take them (Variáveis tab, marked
  secret). See configure.md → "When the user has a secret value".
- To give one service another service's secret, use a reference (`${{postgres.DATABASE_URL}}`), never copy.
- Don't write `esk_…` keys into repository files. If the user wants an MCP config in a repo, use an env var
  (`Authorization: Bearer ${ESTEIO_API_KEY}`) or OAuth.

## Errors

- **Tool missing from your list**: your scope doesn't include it. Tell the user: "Esta chave tem escopo `read`;
  para fazer deploy ela precisa de `deploy`. Crie uma chave nova ou reconecte com mais permissão em
  Configurações do workspace → Agentes e API." Don't simulate the action with other tools.
- **Insufficient scope / forbidden environment / forbidden project**: same as above; name the scope or the
  environment the credential would need.
- **401 / expired**: OAuth tokens refresh automatically; if the grant expired or was revoked, the user must
  reconnect (`/mcp` in Claude Code, or the connector settings in claude.ai). API keys expire on their date: the
  user creates a new one.
- **Plan limit** (`plan_limit`): quote the message, name the plan that fits. Upgrades are done in the
  dashboard.
- **Capacity** (`insufficient_capacity`): the beta cluster is full for that size. The previous deploy keeps
  running. Retry later or request less.
- **Rate limited** (429): wait and retry once; don't loop.
- **Conflict** (409, e.g. `domain_taken`, `not_rollbackable`): explain and pick a different action with the
  user.

## Audit

Every action you take is recorded in the workspace audit log with the user's name and the agent/credential
name. Act as if the owner will read it.

## Revoking

The user revokes OAuth grants and API keys in the dashboard (Configurações do workspace → Agentes e API).
Revocation is immediate; pending approvals from that credential stop being executable.
