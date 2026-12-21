# Deploying on our Coolify

The class has its own Coolify at **https://server.asumics.online**. You connect a repo, Coolify builds it and runs it on our app server, and your app gets an `https://<name>.asumics.online` address with a certificate already sorted. Push to your branch and it redeploys.

Everyone shares one app server (4 CPU, 8 GB RAM), so the rules below are there to stop one app from taking everyone else's down.

## Getting in

1. Joseph sends you an invite to the Coolify team. Open it and make your account.
2. If you want to deploy from scripts or GitHub Actions, make your own API token under **Keys & Tokens → API tokens**. Give it the least it needs: `deploy` to trigger deploys, `read` to look things up. Only ask for `write` if you're creating resources from code.

## House rules

- One Coolify project per group, named like the group repo (`nlp-group-1`, `se-company-a`). Work only inside your own group's project.
- Always deploy to the server called **asumics-apps**. Never pick `localhost`: that is the small box that runs the dashboard, and an app there can take Coolify down for everyone.
- Set a memory limit on every app (see step 8 below). Start at 512 MB. Ask in the group chat before going above 1 GB.
- Secrets go in Coolify's environment variables, never in the repo.
- Databases never get a public port. Your app reaches them over Coolify's internal network.
- Addresses are one level deep: `nlp1-api.asumics.online` works, `api.nlp1.asumics.online` doesn't (Cloudflare's free certificate only covers one level).
- Don't add DNS records for your app. The wildcard `*.asumics.online` already covers it.
- No model training on the server. Train on Colab or Kaggle and serve a small copy here: [serve-a-model.md](serve-a-model.md).
- Delete apps and databases you've finished with.

## Deploying an app

1. **Projects →** your group's project **→ + New**.
2. Pick the source:
   - Repo in the `ASU-MICS-2028` org: **Private Repository (with GitHub App)**, then the `asu-mics-2028-server` app. Your repo and branch appear in the list.
   - Public repo anywhere else: **Public Repository** and paste the URL.
3. Server: **asumics-apps**.
4. Build pack:
   - **Dockerfile** if the repo has one. This is the most predictable.
   - **Nixpacks** if it doesn't. Coolify works out how to build it.
   - **Docker Compose** if you run several services together. Publish no ports in that file (the server's 80 and 443 belong to the proxy), and give each service its own `mem_limit`.
5. **Ports Exposes:** the port your app listens on (e.g. `3000`, `8000`). Your app must listen on `0.0.0.0`, not `127.0.0.1`, or the proxy can't reach it.
6. **Domains:** `https://<name>.asumics.online`. Use something with your group in it so names don't clash.
7. **Environment Variables:** add your keys and settings here. Tick "Build variable" only for values the build step needs.
8. **Resource Limits** (in the app's settings): set the memory limit, e.g. `512m`.
9. **Deploy**, then watch the deployment log. Once it's green, open your address.

Pushes to the branch you picked redeploy the app on their own (the GitHub App sends Coolify a webhook).

## Databases

**+ New → Database**, pick one (PostgreSQL, MySQL, Redis, MongoDB and so on) and put it on **asumics-apps**. Copy the **internal** connection URL from the database page into your app's environment variables.

Turn on backups: the database's **Backups** tab, add a schedule (daily is fine), and tick the S3 storage called **ASUMICS-Backup**. Backups then go to Cloudflare R2 and survive even if the server dies.

## Deploying from GitHub Actions or a script

The app's ID is the last part of its page URL in Coolify. With your own `deploy` token:

```bash
curl -X POST -H "Authorization: Bearer $COOLIFY_TOKEN" \
  "https://server.asumics.online/api/v1/deploy?uuid=<app-id>"
```

In GitHub Actions, put the token in a repo secret (`COOLIFY_TOKEN`), never in the workflow file.

Tokens contain a `|`. In a `.env` file, put quotes around the token, or the shell runs its second half as a command and prints it.

## Files the app needs but the repo can't hold

Licensed data and model weights stay out of the repo and the image. Add a directory mount under the app's **Persistent Storage**, with the server folder `/data/coolify/applications/<app-id>/data` and a path in the container such as `/app/data`. Ask Joseph to copy the files in over SSH. The user your Dockerfile runs as must own the folder if the app writes there.

## When it breaks

| What you see | Usually means |
| --- | --- |
| Build fails | Read the deployment log from the bottom up. Most often a missing build variable or a wrong start command. |
| `503` or "no available server" | Wrong port in Ports Exposes, the app listens on `127.0.0.1`, or the container crashed. Check the app's **Logs** tab. |
| Container restarts, exit code `137` | It ran out of memory. Fix the leak, or raise the limit a little and say so in the group chat. |
| Cloudflare error `526` on a new address | The certificate isn't issued yet. Wait a minute and redeploy. |
| Cloudflare error `1000` | Your address has its own DNS record pointing at a Cloudflare address, so it skips the wildcard. Coolify can make one by itself if automatic DNS is on. Ask Joseph to delete the record and check that automatic DNS is off. |
| Still stuck | Post the address and a screenshot of the log in the group chat. |

## Prompt: make your repo deployable

Paste everything below the line into Claude Code (or any coding assistant) in your repo.

---

Make this repo deployable on Coolify with a Dockerfile. Read the code first to find how it starts and what it needs.

1. Add a `Dockerfile` that builds and runs the app with the smallest sensible base image, and a `.dockerignore` that keeps out `.git`, `.env`, `node_modules`, virtual envs, data and model files.
2. Make the app listen on `0.0.0.0` and on the port from the `PORT` environment variable, with a default. Tell me the port.
3. Move every secret and setting that changes between machines into environment variables. Never hard-code a key.
4. Add a cheap health route (e.g. `GET /health` returning 200) if it's a web service.
5. Build the image locally and run it once to prove it starts. Report the command and what you saw.
6. Add a short "Deploying" section to the README listing every environment variable (name, what it's for, an example with no real secret) and the port.

Don't change how the app behaves. Keep the diff small.

---

## What we've learned

Coolify lists every app and when it last deployed, so this isn't a log of deploys. Add a line, as a PR here, when a deploy hits something the next group could trip over, or when your setup is worth copying.

- **Several services in one app:** SE Company A's Twɛn (web app, API, SMS worker and PostgreSQL) runs on the Docker Compose build pack from [`deploy/compose.coolify.yaml`](https://github.com/ASU-MICS-2028/se-company-a-capstone/blob/coolify-deploy/deploy/compose.coolify.yaml). Coolify makes the passwords (`SERVICE_PASSWORD_*`). The first deploy took 164 s. (19 Dec 2026)
- **Cloudflare error `1000` right after a first deploy:** Twɛn's address had its own DNS record, made by Coolify's automatic DNS, until it was deleted. See the table above. (19 Dec 2026)
- **Large data and a model on the CPU:** NLP Group 1's What Did My MP Say? builds from a [`Dockerfile`](https://github.com/ASU-MICS-2028/nlp-group-1-capstone/blob/main/Dockerfile) and keeps 678 MB of licensed data on a directory mount, not in the image. It peaks at 2.7 GB with voice, so it has a 3 GB limit. The first build took 562 s, and the first visit after a deploy takes about a minute while the data loads. (19 Dec 2026)
- **Deploy API needs `POST`:** a plain `GET` to `/api/v1/deploy` now returns `405`. The example above already uses `POST`; update any older scripts. (21 Dec 2026)
