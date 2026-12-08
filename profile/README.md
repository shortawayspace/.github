### 👋 Welcome to ShortAway

This is the private GitHub organization of [shortaway.com](https://shortaway.com/en).

ShortAway is a platform that connects homeowners with trusted local concierges who take care of their short-term rental: check-ins, cleaning, and guest care.


| What | Link |
| --- | --- |
| 🌐 Website | [shortaway.com](https://shortaway.com/en) |
| 🖥️ Frontend | [shortaway.77-216-154-82.sslip.io](https://shortaway.77-216-154-82.sslip.io/en) |
| ⚙️ Backend (Strapi admin) | [cms.shortaway.77-216-154-82.sslip.io/admin](https://cms.shortaway.77-216-154-82.sslip.io/admin) |
| 🚀 Dokploy (hosting) | [dokploy.digitaalcollectief.dev](https://dokploy.digitaalcollectief.dev/) |
| 📦 Container images (GHCR) | [github.com/orgs/shortawayspace/packages](https://github.com/orgs/shortawayspace/packages) |
| 🔐 Passwords (Bitwarden) | [vault.bitwarden.com](https://vault.bitwarden.com/) |
| 💬 Slack | [Join the ShortAway Slack](https://join.slack.com/t/shortaway/shared_invite/zt-4f81fgm03-f8jayjmWTlWsgvB5cCQR0g) |


### 🚢 How the backend is deployed

The backend is built as a Docker image, stored in the **GitHub Container Registry (GHCR)** and run by **Dokploy**.

<img width="1046" height="572" alt="image" src="https://github.com/user-attachments/assets/aa72747e-29f5-4441-99b8-136ec66f4c1b" />



1. **Merge to `main`** in [`short-away-backend`](https://github.com/shortawayspace/short-away-backend).
2. **GitHub Actions** lints, tests and builds the image, boots it and checks `/_health`, then pushes it to GHCR as `ghcr.io/shortawayspace/short-away-backend:latest` and `:<commit-sha>`.
3. GitHub Actions calls the **Dokploy deploy webhook** (the `DOKPLOY_DEPLOY_WEBHOOK` secret).
4. **Dokploy** pulls `:latest` from GHCR and restarts the container.
5. The new version is live at [cms.shortaway.77-216-154-82.sslip.io](https://cms.shortaway.77-216-154-82.sslip.io/admin).

Pull requests that change the Dockerfile or dependencies only build and boot the image: nothing is pushed or deployed. To roll back, point Dokploy at an earlier `:<commit-sha>` tag.

### Contact

Questions? Reach out in our [Slack workspace](https://join.slack.com/t/shortaway/shared_invite/zt-4f81fgm03-f8jayjmWTlWsgvB5cCQR0g).
