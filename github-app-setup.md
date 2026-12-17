# Selfonom GitHub App setup

Selfonom is a multi-chain personal AI agent platform powered by Self Intelligence. A GitHub installation links the user's identity and repository infrastructure; it does not determine the agent's blockchain network or enable an execution integration. See [the multi-chain architecture](multi-chain-architecture.md) for network, wallet, provider, and protocol capability requirements.

The product domain is **selfonom.com**. The domain must be connected to the published application, and `/api/*` must reach the API server. Registering URLs does not publish the app or connect DNS.

## GitHub registration form

| Field | Value |
| --- | --- |
| GitHub App name | `Selfonom` if available; otherwise use an available name and save its actual slug |
| Description | `Deploy and manage your personal Selfonom AI agent frontend in your own GitHub repository, connected to Selfonom infrastructure.` |
| Homepage URL | `https://selfonom.com` |
| Redirect URI / Callback URL | `https://selfonom.com/api/github/callback` |
| Allow wildcard matching | Off |
| Expire user authorization tokens | On |
| Request user authorization (OAuth) during installation | On |
| Enable Device Flow | Off |
| Setup URL | Blank: OAuth during installation uses the callback instead |
| Redirect on update | Off |
| Webhook Active | Off until the published backend and webhook secret are ready; then On |
| Webhook URL | `https://selfonom.com/api/github/webhook` |
| Webhook secret | Use the same random secret stored in the backend as `WEBHOOK_SECRET` |
| SSL verification | Enabled, if shown |
| Where can this GitHub App be installed? | Any account |

Repository permissions for the planned repository-and-Actions provisioning flow:

- Administration: Read & write.
- Contents: Read & write.
- Pages: Read & write.
- Workflows: Read & write.
- Actions: Read-only. Change to Read & write only if implementing dispatch/rerun/cancel.
- Metadata: Read-only.
- Other repository, organization, account, enterprise permissions: No access.

Subscribe to Repository and Workflow run. Add Page build only for branch-based builds. Installation lifecycle and user authorization revocation events are delivered automatically. Do not enable unrelated security advisory events.

Users should enter through `https://selfonom.com/api/github/connection` before installing, so the callback has a browser-bound, one-use state. Opening an installation link directly from GitHub without first starting Selfonom setup will not establish a trusted local connection. Return to Selfonom to connect and verify the installation.

## Backend configuration

Store the following in the project's secure Secrets panel; never place credentials in the frontend or agent repository:

| Key | Source |
| --- | --- |
| `GITHUB_APP_ID` | GitHub App settings → App ID (numeric, not Client ID) |
| `GITHUB_APP_SLUG` | Actual slug in `https://github.com/apps/<slug>` |
| `GITHUB_CLIENT_ID` | GitHub App settings → Client ID |
| `GITHUB_CLIENT_SECRET` | GitHub App settings → Generate a new client secret |
| `GITHUB_APP_PRIVATE_KEY` or `GITHUB_APP_PEM` | GitHub App settings → Generate a private key; paste the complete PEM including its BEGIN/END lines. Either key name is accepted. |
| `WEBHOOK_SECRET` | The same random secret entered in the GitHub webhook form; `GITHUB_WEBHOOK_SECRET` is also accepted and takes precedence |
| `GITHUB_TOKEN_ENCRYPTION_KEY` | A dedicated random 32-byte key, encoded as exactly 64 hexadecimal characters |
| `SESSION_SECRET` | Existing application secret; keep stable |

`SELFONOM_PUBLIC_URL` defaults to `https://selfonom.com`. It may be explicitly configured to that origin. For a different test origin, change it deliberately and register its exact callback in GitHub; do not enable wildcard redirects.

Generate random secrets privately with a password manager or a local cryptographic generator. Do not paste them in chat. Keep the token encryption key stable; changing or losing it makes existing encrypted credentials unreadable and requires reconnecting GitHub.

## Implemented scope

- Authorization with PKCE, browser-bound state, expiry, and single-use attempts.
- GitHub connections keyed by GitHub's numeric user ID, encrypted access/refresh tokens, and persistent hashed cookie sessions.
- Refresh-token rotation protected against concurrent refresh requests.
- Installation linking verified using both the user's GitHub access and an App-authenticated installation lookup.
- Raw-byte webhook HMAC verification before parsing, transactional duplicate-delivery handling, installation lifecycle status updates, and session invalidation on user authorization revocation.
- A connection/status page and local disconnect action with CSRF protection.

This is a GitHub connection, **not** an implementation of Selfonom's wallet, agent runtime, repository provisioning, or Pages deployment. No agent or wallet is created by a callback or a webhook. A later provisioner must link the existing Selfonom agent identity instead of inventing another one, and must verify repository access before every privileged operation.

Disconnect removes locally stored tokens and all local sessions for that GitHub identity. It does not uninstall or revoke the App on GitHub, delete a repository, or delete an agent/wallet. GitHub account settings remain the place to uninstall/revoke the App.

Installation access is a cached setup status, not a durable authorization grant. Events can arrive out of order. Any future provisioner must recheck current permissions and suspension status with GitHub. Organization approval requests may need an organization owner before installation completes.

Apply the additive development schema with `pnpm --filter @workspace/db run push`; apply the same schema through the production publishing migration process before going live.

## Hosting policy

GitHub Pages restricts free hosting for commercial SaaS and websites primarily facilitating commercial transactions, and warns against sensitive transactions. The full Selfonom trading/swap/vault UI needs a hosting-policy decision; backend signing alone does not remove that restriction. The GitHub connection implementation does not silently change the user's requested product model.

Sources:
- https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app
- https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-a-user-access-token-for-a-github-app
- https://docs.github.com/en/rest/pages/pages#create-a-github-pages-site
- https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
