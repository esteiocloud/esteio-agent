# Operate: verify, logs, metrics, troubleshoot, release control

Reads (scope `read`): `get_service`, `list_deployments`, `get_deployment_logs` (build or runtime, tail),
`get_service_logs` (tail, since), `get_metrics`. Actions (scope `deploy`): `deploy` (redeploy latest),
`rollback`, `restart_service`, `stop_service`, `start_service`.

## Verify a deploy

You have a deployment id from a create, `deploy`, `rollback`, `set_variables` or `update_service` call.

1. Poll `list_deployments` for that service and find **that id**. Don't substitute a newer deployment someone
   else started; if yours became `cancelled` because a newer one superseded it, say so and follow the new one.
2. Poll gently: every 20–30 s during `queued`/`building`/`pushing`, every 5–10 s during `deploying`. While it
   builds, `get_deployment_logs` (build, tail) shows progress; give the user a short progress line now and
   then, not every poll.
3. Outcome:
   - `active`: done. `get_service` for the URL. Optionally hit the health path or check runtime logs for a
     clean start.
   - `build_failed` / `push_failed`: read the build log tail, find the first real error, see Troubleshooting.
   - `deploy_failed` / `unhealthy`: the image built but the container didn't become healthy. Read runtime
     logs (`get_deployment_logs` runtime, or `get_service_logs`).
   - `cancelled`: superseded by a newer deploy, or cancelled by a user.
4. A failure never takes the previous active deploy down: tell the user the old version is still serving.
5. If you stop polling before an outcome, say "o deploy ainda está em andamento" with the id and stage. Never
   "deployed successfully" without `active`.

Source builds typically take 7–10 minutes; image deploys and redeploys of an existing image are fast.

## Troubleshooting

Start from logs, not guesses. Quote the relevant 1–5 log lines to the user (with secrets redacted, which the
server already does unless the credential has `secrets`).

| Symptom | Likely cause | Fix |
|---|---|---|
| `unhealthy`, nothing in runtime logs about listening | App listens on `localhost` or a fixed port | Listen on `0.0.0.0:$PORT`, or `update_service port=<the port the app uses>` |
| `unhealthy` with a health check path set | Path returns non-2xx or is slow at boot | Fix the endpoint or clear `healthcheckPath` |
| `build_failed`, "no start command" / language not detected | Railpack couldn't infer it | Add a start script, set `startCommand`, or add a Dockerfile |
| `build_failed` after ~15/30 min | Build timeout for the plan | Cache dependencies, slim the build, or upgrade |
| Crash loop, `OOMKilled`, exit 137 | Memory limit | `update_service memoryMb=…` within the plan, or reduce usage |
| App can't reach the database | Wrong reference name or variable key | `list_variables` on both services, fix the `${{…}}` reference |
| Log says `variável não encontrada` | Reference to a key that doesn't exist | Fix the key/service name, redeploy |
| "Sem capacidade no cluster" | The beta cluster is full for that size | Retry later or request less CPU/memory; previous deploy stays up |
| Free service stopped mid-day | Free plan 5 h/day limit reached | Comes back at midnight (Brasília), or upgrade |
| Logs empty for older periods | Retention by plan (Free 1 day, Hobby 7, Pro/Scale 30) | Nothing to recover |

`get_metrics` gives CPU and memory over time (7-day retention). Use it to confirm memory pressure before
raising limits, and to show the effect after.

## Release control

- `deploy`: redeploy the latest source (new build for GitHub services). Use after fixing code that was pushed,
  or to apply shared-variable changes.
- `restart_service`: restart the running containers, same image, no build. For a stuck process.
- `rollback`: go back to a previous deployment that reached `active` (the last 5 images are kept). Ask for
  explicit confirmation on production and name the deployment you're returning to (commit, date).
- `stop_service`: scales to zero; the app goes offline (volumes and data are kept, volume still billed).
  Confirm first. `start_service` brings it back.

Each of these returns a deployment or status: verify as above. Under an approval policy of `all`, any of them
may return an approval link instead: see access.md.
