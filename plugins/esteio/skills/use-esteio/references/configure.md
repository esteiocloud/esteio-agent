# Configure: variables, domains, environments, service settings

Tools: `list_variables` (read), `set_variables`, `delete_variable`, `update_service`, `add_domain` (deploy),
`create_environment`, `delete_domain`, `delete_environment` (admin, usually gated by approval).

## Variables

- Belong to one service in one environment. Environment-shared variables are read by reference
  (`${{shared.KEY}}`).
- `list_variables` returns names; secret values come back redacted unless the credential has the `secrets`
  permission. Even then, never print secret values in the chat; say "está definida" / "está vazia".
- `set_variables` sets several keys at once and **never echoes values back**. Don't repeat the values in your
  answer either; list the keys you set.
- Saving variables on a running service **redeploys it immediately** with the same image (no rebuild). On a
  stopped service the values apply at the next deploy. Tell the user before changing production variables.
- Keys: letters, digits and `_`, not starting with a digit. Reserved, set by the platform:

| Key | Value |
|---|---|
| `PORT` | Port the app must listen on (default 8080) |
| `ESTEIO_ENVIRONMENT` | Environment name |
| `ESTEIO_SERVICE_NAME` | Service name |
| `ESTEIO_PUBLIC_DOMAIN` | Generated public domain, without `https://` |
| `ESTEIO_PRIVATE_DOMAIN` | Private address inside the environment |
| `ESTEIO_GIT_COMMIT_SHA` | Deployed commit (GitHub services) |

- References: `${{service.KEY}}` (another service in the same environment), `${{shared.KEY}}`, `${{KEY}}`
  (same service). Example: `API_URL=https://${{api.ESTEIO_PUBLIC_DOMAIN}}`.
- Private networking: services in the same environment reach each other at `ESTEIO_PRIVATE_DOMAIN` on port 80,
  forwarded to the target's `PORT`. Other environments and projects are not reachable.

### When the user has a secret value

If a value is a password, token or API key the user owns (Stripe key, OpenAI key, SMTP password):

- Prefer the dashboard: ask the user to paste it in the service's **Variáveis** tab (*Editar como texto*
  accepts `.env` format) and mark it secret. Phrase it like: "Cole o valor de `STRIPE_SECRET_KEY` na aba
  Variáveis do serviço `api` (marque como secreta). Assim a chave não passa por esta conversa."
- If the user already pasted it in the chat, you may set it with `set_variables` (it is already exposed), then
  suggest rotating it if the conversation is shared or logged.
- App-internal secrets (session or JWT signing keys) can be random values you generate and set; don't display
  them.
- Never read a secret from one service to copy it into another: use a reference.

## Custom domains

1. `add_domain` with the hostname (e.g. `app.empresa.com.br`). Up to 10 custom domains per service; only HTTP
   services with a generated domain accept them (databases don't).
2. It returns two DNS records for the user to create at their DNS provider:
   - `CNAME` from the hostname to the service's generated domain (`<name>-<id>.up.esteio.cloud`);
   - `TXT` at `_esteio-verify.<hostname>` with the verification token (proves ownership).
   Show both exactly as returned.
3. Esteio re-checks in the background for about two hours; once the TXT and CNAME resolve, the domain goes
   `pending` → `issuing` → `active` and the certificate is issued. `get_service` shows the status.
4. Apex domains (`empresa.com.br`) can't have a CNAME: use CNAME flattening / ALIAS at the DNS provider, or
   redirect the apex to `www`.
5. Cloudflare: keep the record **DNS only** (grey cloud) until the domain is active; certificate validation
   uses HTTP on port 80. After that, proxy is fine with SSL mode **Full (strict)**.

`delete_domain` removes a custom domain (admin scope, usually needs approval).

## Environments

- `create_environment` (admin scope) copies the project into a new isolated environment (`staging`, a
  preview). Counts against the plan (Free 2, Hobby 6, Pro 20, Scale 50 per workspace).
- Each environment has its own services, variables, domains and private network.
- `delete_environment` deletes every service in it and their volumes. Destructive: confirm, expect approval.

## Service settings (`update_service`)

Fields: `name`, `branch`, `rootDir`, `builder` (`auto` | `dockerfile` | `railpack`), `dockerfilePath`,
`buildCommand`, `startCommand`, `port`, `healthcheckPath`, `replicas`, `cpuMillis`, `memoryMb`, `autoDeploy`,
`volumeMountPath`, `volumeSizeGb`, `image` (image services only).

- Build fields (`branch`, `rootDir`, `builder`, `dockerfilePath`, `buildCommand`) trigger a new build.
- Runtime fields (`startCommand`, `port`, `healthcheckPath`, `replicas`, CPU, memory, volume, `image`)
  trigger a redeploy.
- Limits are per service by plan; going over returns a plan-limit error.
- Volumes can grow but never shrink. A service with a volume should stay at 1 replica (the disk lives on one
  node). Removing the volume (`volumeMountPath: null`) deletes its data: treat as destructive.
- Every change returns a deployment when it triggers one: verify it (operate.md).
