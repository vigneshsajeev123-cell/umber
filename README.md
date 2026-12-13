# Umber

Goofy rider-facing passkey punch prototype. The static page never stores punch data in the browser and never contains a GitHub credential. The Cloudflare Worker serves the page, verifies WebAuthn passkeys, applies the one-punch-per-day rule, and writes the records to a private GitHub repository.

## Deploy from GitHub

The GitHub repository is the source. GitHub Actions deploys the page and API together to Cloudflare Workers, which is needed for passkey verification and protected database writes. GitHub Pages by itself cannot run this backend.

1. Create a separate **private** GitHub repository named `umber-data`. Keep the app/source repo public if you want; never put rider records or tokens in it.
2. In Cloudflare, create a KV namespace for short-lived passkey challenges. Replace `REPLACE_WITH_KV_NAMESPACE_ID` in `wrangler.toml` with its ID.
3. Configure a stable Worker hostname. Replace the `RP_ID` and `ORIGIN` placeholders in `wrangler.toml` with the exact hostname and origin, for example `umber.yourdomain.com` and `https://umber.yourdomain.com`. Passkeys are tied to this hostname; do this before enrolling riders.
4. In the GitHub repository's **Settings → Secrets and variables → Actions**, add `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`. The API token needs permission to deploy Workers. After completing the Cloudflare setup below, add the repository variable `UMBER_DEPLOY_ENABLED` with value `true`. Pushes to `main` will then deploy the app. You can also run the workflow from **Actions → Deploy Umber → Run workflow**.
5. In the deployed Worker settings, add these as **secrets**:
   - `GITHUB_TOKEN`: a fine-grained GitHub token limited to the private `umber-data` repository with Contents read/write access.
   - `ADMIN_KEY`: the private admin enrollment/editor code. The app asks for it at admin login and rider enrollment. It is sent over HTTPS and is not saved in the page or browser storage. Do not share it. The code shared in chat is short; use a long, unique code before public launch.

`DATA_REPO` is set to `vigneshsajeev123-cell/umber-data`; change it in `wrangler.toml` if you choose a different private data repo. The Worker creates `data.json` on the first successful registration. `TIME_ZONE` determines when the daily punch resets; it is set to `Asia/Kolkata` here.

## What the passkey does

The rider's phone or computer asks for its local verification method: fingerprint, face unlock, device PIN, or another passkey method. Umber does not receive or store a fingerprint image. The server verifies the signed WebAuthn response against the registered public key before saving a punch.

Only someone with the admin enrollment code can add a rider. Enroll each rider on the device they will use to punch. A passkey proves control of that enrolled device, not a rider's real-world identity, so the admin should check who is being enrolled.

The data repository is private, and only the Worker uses its write token. Git commit history gives you an audit trail, but GitHub does not make the data tamper-proof: you, anyone with data-repo write access, or someone who obtains the Worker secret can change it. Protect your GitHub and Cloudflare accounts with passkeys/2FA and keep the data repo's write-access list limited to you.

## Admin database editor

Use the small **Admin** box at the bottom of the page. Enter the admin code to load the complete database JSON, edit it in the page, then choose **Save changes**. Saves go through the Worker to the private GitHub repo, are checked for valid rider/passkey/punch data, and create a Git commit. If another save happened since the editor loaded, reload before saving so you do not overwrite newer records. To remove a mistaken punch, delete its object from the `punches` array and save. Do not remove or alter a rider's `credential` unless you intend to reset their passkey.

## API routes

- `GET /api/state` returns public rider names, punch counts, and punch dates/times, never passkey keys.
- `POST /api/register/options` and `/api/register/verify` run passkey enrollment.
- `POST /api/punch/options` and `/api/punch/verify` issue and verify a punch.
- `/api/admin/login` starts a short-lived admin session; `/api/admin/data` reads or saves the full database for that session.

Challenge records expire after a few minutes. The Worker checks the authenticator's user-verification flag and enforces one punch per rider per configured local day. GitHub's file SHA is used to detect concurrent updates and retry them.
