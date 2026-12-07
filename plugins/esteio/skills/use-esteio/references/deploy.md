# Deploy: projects, services, one-click apps, databases

Tools: `create_project`, `create_service_from_github`, `create_service_from_image`, `search_catalog`,
`deploy_app`, `add_database`, `set_variables` (scope `deploy`). Reads: `list_projects`, `get_project`.

## Where to put it

1. `list_projects`. If a project already matches the repo or product name, add the service there. Create a
   new project only when the user asks for one or nothing matches. App names like `api` or `site` are service
   names; the project is the product (repo or folder name).
2. A new project comes with the `production` environment. Use it unless the user named another one, or the
   credential is restricted to another environment (`whoami`).
3. Check the plan before you build something it can't run (see "Plan limits" below).

## From a GitHub repository

`create_service_from_github` with the repo (`owner/repo` or URL), branch, and for monorepos the root directory
(`apps/api`). One service per deployable app in a monorepo, all pointing at the same repo.

- Public repos work by URL. Private repos and deploy-on-push need the Esteio GitHub app, which the user
  installs in the dashboard (Configurações do workspace → GitHub). You cannot install it; credentials never
  reach GitHub linking. If the repo is private and not visible, say so and point there.
- Builder: `auto` (default) uses the repo's `Dockerfile` if present, otherwise Railpack detects the language
  (Node.js, Python, Go, Ruby, PHP, Java, Rust and more). `dockerfile` forces a Dockerfile at a custom path;
  `railpack` ignores the Dockerfile.
- The app must listen on `0.0.0.0:$PORT`. The platform injects `PORT` (default 8080) and routes traffic to it;
  `EXPOSE` is ignored. Listening on `localhost` or a hard-coded port is the most common reason for an
  `unhealthy` deploy. If you can read the user's code, check this before deploying.
- Build limits: 2 vCPU, 4 GB memory, 10 GB disk. Timeout 15 min on Free, 30 min on paid plans.
- Expect 7–10 minutes for a source build (sandboxed builders, cold cache on the first build). Tell the user up
  front: "O build do código-fonte leva uns 7 a 10 minutos; vou acompanhando."

## From a Docker image

`create_service_from_image` with a public reference (`ghcr.io/org/app:1.4.2`, `nginx:1.27-alpine`). Private
registries are not supported yet. Pin a tag; avoid `latest` for production. To ship a new version later,
`update_service` with the new `image` (this redeploys). Image deploys skip the build and are usually up in
under a minute.

## One-click apps

1. `search_catalog` with what the user wants ("n8n", "whatsapp", "chatwoot", "postgres"). Use the returned id;
   don't guess ids.
2. `deploy_app` with that id. It creates the databases the app needs, then the app, with passwords generated
   and variables already wired by reference. One deploy per created service.
3. Report every service it created and follow each deployment until `active` (see operate.md). Apps with a
   first-run admin password store it in a secret variable: tell the user to open the service's **Variáveis**
   tab in the dashboard to read it. Do not print it.

Catalog apps include Evolution API, Evolution Go, WAHA, n8n, Chatwoot, Typebot, Flowise, Open WebUI,
Uptime Kuma, WordPress, Ghost, Metabase, Directus, Umami, Vaultwarden, Grafana and many more. Some need more
memory than the Free plan allows; `deploy_app` then fails with a plan-limit error: say which plan fits.

## Databases

`add_database` with `postgres`, `redis`, `mysql` or `mongo` in the same environment as the app. Each one is a
container with the official image, a 1 GB volume and a generated password. They are only reachable on the
environment's private network, never from the internet. No replicas, failover or automatic backups in the
beta: say so if the user is putting important data there.

Connection variables each template exposes:

| Template | Use in the app |
|---|---|
| Postgres | `DATABASE_URL` (also `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE`) |
| Redis | `REDIS_URL` (also `REDISHOST`, `REDISPORT`, `REDIS_PASSWORD`) |
| MySQL | `MYSQL_URL`, `DATABASE_URL` |
| MongoDB | `MONGO_URL`, `DATABASE_URL` |

### Wire the app to the database

Set a **reference**, never the literal connection string:

```
set_variables  service=api  DATABASE_URL=${{postgres.DATABASE_URL}}  REDIS_URL=${{redis.REDIS_URL}}
```

- The part before the dot is the database **service name** as returned by `add_database` / `get_project`
  (matching is case-insensitive). If it was created as `api-postgres`, the reference is
  `${{api-postgres.DATABASE_URL}}`.
- References resolve at each deploy, so a rotated password only needs a redeploy of the dependents.
- `${{shared.KEY}}` reads an environment-shared variable.
- An unknown reference resolves to an empty string and the deploy log shows
  `variável não encontrada: …` or `serviço não encontrado na referência: …`. Check names if the app can't
  connect.
- Setting variables on a running service redeploys it right away with the same image (no rebuild).

Use the variable name the app's code actually reads (check `.env.example`, config files, the framework's
convention). If it expects separate host/port/user, reference `PGHOST`, `PGPORT` etc. instead.

## Plan limits

| | Free | Hobby | Pro | Scale |
|---|---|---|---|---|
| Services per workspace | 2 | 20 | 100 | 300 |
| Environments per workspace | 2 | 6 | 20 | 50 |
| CPU / memory per service | 0.25 vCPU / 256 MB | 1.5 vCPU / 1.5 GB | 2 vCPU / 4 GB | 4 vCPU / 8 GB |
| Replicas | 1 | 2 | 5 | 10 |
| Volume | 1 GB | 10 GB | 30 GB | 100 GB |

On Free, each service runs up to 5 hours per day (resets at midnight, Brasília time) and is paused after that.
MySQL and MongoDB need 512 MB and don't fit the Free plan; an app + Postgres uses both Free service slots.
Values are provisional during the beta; on a plan-limit error, quote the error and suggest the plan, don't
argue with it. Upgrading is done by the user in the dashboard (billing is never reachable by credentials).

## After creating

Every create call returns a deployment id. Go to operate.md → "Verify a deploy" and follow it to `active`.
Then give the user the public URL from `get_service`.
