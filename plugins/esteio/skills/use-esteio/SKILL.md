---
name: use-esteio
description: >
  Operate Esteio Cloud (esteio.cloud), the Brazilian PaaS, through its MCP server: create projects, deploy from
  GitHub or a Docker image, launch one-click apps (n8n, Evolution API, Chatwoot and more), add Postgres, Redis,
  MySQL or MongoDB and wire them with variable references, set variables, add custom domains, read build and
  runtime logs and metrics, redeploy, roll back, restart or stop services, and troubleshoot failed deploys.
  Use this skill whenever the user mentions Esteio, esteio.cloud, *.up.esteio.cloud, "subir", "publicar",
  "fazer deploy", "colocar no ar", deploys, services, environments, logs, domains or databases while the
  `esteio` MCP server is connected, even if they don't say "Esteio" explicitly. Also use it when a tool returns
  an approval link (HTTP 202 / pending approval) or a scope error.
---

# Use Esteio

Esteio Cloud runs containers in São Paulo, billed in BRL. You act through the `esteio` MCP server
(`https://esteio.cloud/api/mcp`), authenticated by OAuth or by an `esk_…` API key that the user created. The
server, not you, decides what you may do: scopes, environment restrictions and approvals are enforced there.
Never try to get around them.

The user speaks Portuguese most of the time. Answer in the user's language; the tools already return pt-BR text.

## Resource model

- **Workspace**: team and billing. A credential is bound to exactly one workspace.
- **Projeto** (project): one product. Created with a `production` environment.
- **Ambiente** (environment): isolated copy of the project (`production`, `staging`…). Own services, variables,
  private network. Environments per workspace by plan: Free 2, Hobby 6, Pro 20, Scale 50.
- **Serviço** (service): one container. Source is a GitHub repo, a public Docker image, a database template, or
  part of a one-click app. HTTP services get `<name>-<id>.up.esteio.cloud` with HTTPS.
- **Deploy** (deployment): one release of a service. Lifecycle: `queued` → `building` → `pushing` →
  `deploying` → `active`. Failures: `build_failed`, `push_failed`, `deploy_failed`, `unhealthy`. Also
  `cancelled` (superseded) and `removed` (replaced by a newer active deploy). A failed deploy never takes the
  previous active one down.
- **Variáveis**: per service per environment, plus environment-shared ones. Reference syntax
  `${{service.KEY}}`, `${{shared.KEY}}`.
- **Domínios**: generated `*.up.esteio.cloud`, plus up to 10 custom domains per service (CNAME + TXT).
- **Bancos**: Postgres, Redis, MySQL, MongoDB as containers with a volume, private to the environment.

## First call

Call `whoami` once per session before any mutation. It tells you the workspace, your effective scope (`read`,
`deploy` or `admin`), which projects/environments you are restricted to, when the credential expires, whether
you can see secret values, and the workspace approval policy (`none`, `destructive` or `all`). Plan around it:
if you are restricted to `staging`, do not offer to touch `production`.

Tools you are not allowed to use are not listed at all. If the user asks for something and the tool is
missing, that is a scope question, not a bug: see [access.md](references/access.md).

## Routing

| Intent | Reference |
|---|---|
| Create a project, deploy a repo or image, one-click app, add a database, wire variables | [deploy.md](references/deploy.md) |
| Is it up? Logs, metrics, failed build, crash, redeploy, rollback, restart, stop | [operate.md](references/operate.md) |
| Variables, shared variables, custom domains, environments, service settings | [configure.md](references/configure.md) |
| Approval links, scopes, API keys, secrets, errors, revoking access | [access.md](references/access.md) |

Most requests need one or two references. "Deploy and check it works" = deploy.md + operate.md.

## Rules

1. **Resolve context before mutating.** Know the workspace, project, environment and service by id
   (`list_projects`, `get_project`, `get_service`). Names are not unique across environments. If the user
   didn't say which environment and the project has more than one, ask.
2. **Never report a deploy as successful without observing `active` for that deployment id.** Creating a
   service or calling `deploy` only queues it. Follow that exact deployment with `list_deployments` /
   `get_deployment_logs` until it reaches `active` or a failure state. Source builds take several minutes
   (typically 7–10 min, longer on a cold cache); image deploys usually take under a minute. If you stop
   waiting, say the deploy is still running and how to check it, not that it worked.
3. **Approvals are human.** A gated call returns an approval link instead of executing. Show the link, say
   what is waiting and why, and stop. Do not retry the call, do not try a different tool to reach the same
   result, do not ask the user to lower the policy. Check with `get_approval` only when the user says they
   approved, or before you continue a plan that depends on it.
4. **Destructive actions need the user's explicit go-ahead in this conversation**, even when no approval is
   configured: `delete_service`, `delete_environment`, `delete_project`, `delete_domain`, `delete_variable`,
   `stop_service`, and `rollback` on production. State what will be lost first (volumes and their data are
   deleted with the service; there is no trash and no automatic backup).
5. **Secrets stay out of the chat.** Never ask the user to paste a password, token or API key into the
   conversation when they can set it in the dashboard. Never print secret values, even if your credential can
   read them. `set_variables` never echoes values back; don't echo them either. See
   [access.md](references/access.md).
6. **Scope errors are final.** If a call fails for scope, environment restriction or role, tell the user which
   scope or access the credential lacks and where to change it. Never work around it with other tools.
7. **Read back after mutating.** After `set_variables`, `update_service`, `add_domain` and similar, confirm
   with the matching read tool and report what changed.
8. **Don't invent capabilities.** If no tool covers the request (billing, members, GitHub app install, API
   keys, account settings), say so and point to the dashboard at https://esteio.cloud.

## Response format

1. What you did (action, project/environment/service).
2. The result (status, URL, deployment id, approval link if any).
3. What's next, or that it's done.

Keep it short. Example closings in pt-BR:

- "Deploy `dep_…` ativo. O serviço responde em https://api-x2k9.up.esteio.cloud."
- "O build ainda está rodando (etapa *building*, 4 min). Builds do código-fonte levam de 7 a 10 minutos; posso
  continuar acompanhando."
- "Excluir o serviço `worker` em production precisa de aprovação. Um owner ou admin do workspace pode aprovar
  aqui: <link>. O pedido expira em 30 minutos."
