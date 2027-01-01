# Deploy Zeno to Cloudflare

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/EggFine/Zeno/tree/main/deploy/cloudflare)

This template deploys your own Zeno Worker: the coordination plane your machines sync through, and the web client you open in a browser. It runs in your Cloudflare account, and the free plan is enough.

It holds no Zeno code itself. The build (`npm run build`, see `build.mjs`) downloads the latest Zeno release: the Worker source from that tag and the prebuilt web client, checked against the release's `sha256sums`. Set `ZENO_VERSION` (e.g. `v1.0.10`) as a build variable to pin a release.

## Steps

1. Click the button. Cloudflare copies this template to a new repository in your GitHub account and deploys it.
2. When it asks for secrets, enter:
   - `HUB_TOKEN`: a long random string, for example from `openssl rand -hex 32`. Your machines use it to connect. Keep it.
   - `HUB_OWNER_EMAIL`: your email address. Only this address can sign in.
3. Note the Worker address, e.g. `https://zeno.<you>.workers.dev`.
4. On a computer that stays on, connect it as the primary (for Windows, see the [docs](https://zeno.eggfine.com/docs/#button)):

   ```bash
   curl -fsSL https://zeno.eggfine.com/install.sh | bash -s -- --primary https://zeno.<you>.workers.dev --token <HUB_TOKEN>
   ```

   Add more machines with `install.sh` as usual.

## Email login codes

Signing in from a browser or the app sends a code to your email, so the Worker needs a sender. Pick one and add it as a secret in the Worker's Settings → Variables and Secrets:

- Cloudflare Email Routing: turn it on for one of your domains, verify your address, then set `HUB_MAIL_FROM` to an address on that domain (e.g. `zeno@example.com`).
- SMTP: set `HUB_SMTP` to `{"host":"smtp.example.com","port":465,"secure":true,"user":"...","pass":"...","from":"..."}`.

Or fill in `[email]` in the shared `config.toml` and run `zeno cloud deploy` on the primary after `bunx wrangler login`.

## Updates

A new Zeno release does not reach this Worker by itself. To update, open the Worker in the Cloudflare dashboard and retry its latest build, or push any commit to your copy of this template. Or run `bunx wrangler login` once on the primary: it then redeploys the Worker on each Zeno update, as installs from `install.sh --primary` do.

## Coming from Noop

If you made Noop's Worker with its own Deploy to Cloudflare button, Cloudflare builds it from a repository in your GitHub account. Put Zeno's template there and keep the Worker's name, and the Worker is updated in place, with its address, secrets and data:

```bash
git clone https://github.com/<you>/<that repository> worker && cd worker
for f in build.mjs package.json wrangler.jsonc .gitignore README.md; do curl -fsSLO "https://raw.githubusercontent.com/EggFine/Zeno/main/deploy/cloudflare/$f"; done
```

In `wrangler.jsonc`, set `"name"` back to the name the Worker has in the Cloudflare dashboard (`noop`, unless you chose another). Under another name the build fails or makes a second, empty Worker. Then commit and push.

## Changing the address

The first part of a `workers.dev` address is the Worker's name. To change it, for example from `noop` to `zeno`:

1. In the Cloudflare dashboard, open the Worker's Settings, and change Name near the bottom of the page. It stays the same Worker, with its secrets and data. Never delete it or make a new one: the data is in this one. The old address stops working at once.
2. On the primary, write the new address and name in `~/.zeno/data/config.toml`, then run `zeno restart --force`, which waits for running tasks. Your other machines still ask the old address: write the new one in `~/.zeno/zeno.toml` on each, and restart them too.

   ```toml
   [cloud]
   url = "https://zeno.<you>.workers.dev"
   name = "zeno"
   ```

3. If you used the Deploy to Cloudflare button, set the same `"name"` in `wrangler.jsonc` of your copy of this template and push it. A build stops when the names differ.
4. Sign in again on your devices, at the new address: `zeno pair` prints a link for each.
