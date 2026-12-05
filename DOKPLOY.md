# Deploying OctaveTeam (Hermes Agent) on Dokploy

This deploys the gateway and the web dashboard as a single container, built from this repo, at
`https://<your-domain>` with a username/password sign-in.

Files involved:

- `docker-compose.dokploy.yml`: the compose file Dokploy deploys
- `.env.dokploy.example`: the variables to paste into Dokploy

## Before you start

- **Server size.** The image builds from source (Python deps, frontend bundles, Playwright), and a
  full build takes 15–45 minutes. Give the Dokploy server at least 4 GB RAM plus swap, or the build
  can be killed for running out of memory.
- **DNS.** Point an `A` record for your domain (e.g. `hermes.octave-consultancy.com`) at the
  Dokploy server.

## Steps

1. **Create the service.** In Dokploy: Project → **Create Service** → **Compose**.
2. **Source.** Provider **GitHub** → repository `DivineFlame/OctaveTeam`, branch `main`.
   Set **Compose Path** to `./docker-compose.dokploy.yml`. Keep the type as *Docker Compose*,
   not *Stack*, because Stack mode can't build images.
3. **Environment.** Open the **Environment** tab and paste the contents of `.env.dokploy.example`.
   Fill in the four required values:
   - `HERMES_DASHBOARD_PUBLIC_URL`: the exact `https://` domain from step 4
   - `HERMES_DASHBOARD_BASIC_AUTH_USERNAME`
   - `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD`: generate with `openssl rand -hex 32`
   - `HERMES_DASHBOARD_BASIC_AUTH_SECRET`: generate with `openssl rand -hex 32`

   If any of these is missing, the deploy fails right away with a message naming it. That's on
   purpose: without them the dashboard can't start, and the site would only show a 502.
4. **Domain.** Open the **Domains** tab → Add Domain:
   - Service: `hermes`
   - Host: your domain
   - Path: `/`
   - **Container Port: `9119`**
   - HTTPS on, certificate **Let's Encrypt**
5. **Deploy.** Click **Deploy** and follow the build log. After the build, the container shows
   `starting`, then `healthy`, within about 2 minutes. Traefik only routes to it once it's healthy,
   so a short 404 right after a deploy is normal.
6. **First-time setup.** Open the domain, sign in, and configure your model provider in the
   dashboard. Or run the setup wizard once from the server (Dokploy → the service → **Logs/Terminal**
   to find the container name):

   ```sh
   docker exec -it <container-name> hermes setup
   ```

   Everything is saved on the `hermes-data` volume, so it survives redeploys.

## Checking it's healthy

```sh
docker ps --filter name=hermes            # STATUS should read "Up … (healthy)"
docker logs -f <container-name>           # should NOT end with "Goodbye! ☤"
```

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| 502, and logs end with `Input is not a terminal` → `Goodbye! ☤` | The container ran the interactive CLI and exited | Make sure Dokploy uses `docker-compose.dokploy.yml`, which runs `gateway run` |
| 502, and logs show a dashboard auth / provider error | The dashboard failed closed with no sign-in provider | Set the `HERMES_DASHBOARD_BASIC_AUTH_*` variables and redeploy |
| 502 while the container is healthy | The domain points at the wrong port | Domains tab → Container Port **9119** |
| 404 for a minute or two after a deploy | The container is still `starting` | Wait for `healthy` |
| Sign-in page loops, or the browser rejects the session cookie | The dashboard doesn't trust Traefik's `X-Forwarded-Proto` | Check `HERMES_DASHBOARD_PUBLIC_URL` is the exact `https://` address. If it still loops, add Traefik's network to `dashboard.trusted_proxies` in `/opt/data/config.yaml` (a bounded CIDR, never `0.0.0.0/0`) |
| `⚠ install out of sync (pnpm: not installed or outdated)` in the logs | Expected: the runtime image ships without pnpm on purpose (see the Dockerfile) | Ignore it |

## Security notes

- Username/password sign-in is fine for a private deployment. For a dashboard open to the public
  internet, upstream recommends OAuth (`HERMES_DASHBOARD_OAUTH_CLIENT_ID`) or your own OIDC provider.
  See `website/docs/user-guide/docker.md` → *Running the dashboard*.
- The OpenAI-compatible API server (port 8642) is off. If you turn it on, set `API_SERVER_KEY` and
  read `website/docs/user-guide/api-server.md` first.
- Don't remove the auth variables to "make it work". An unauthenticated public dashboard was the
  entry point for a real attack campaign against Hermes installs in June 2026.
