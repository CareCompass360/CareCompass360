# CareCompass360 — Coming Soon site

Lightweight static website for Azure Static Web Apps. No build tooling required.

## Contents
- `index.html` — responsive landing page
- `assets/compass-hero.webp` — AI-generated hero illustration
- `staticwebapp.config.json` — security-related response headers

## Preview locally
Open `index.html` in a browser, or use a local static HTTP server.

## Deploy to Azure Static Web Apps
1. Create a GitHub repository, e.g. `carecompass360-website`, and commit the **contents** of this folder at the repository root.
2. In the Azure portal, create a **Static Web App** (Free plan is sufficient for this landing page). Select GitHub and the repository's `main` branch.
3. Set **Build Presets** to **Custom**, **App location** to `/`, **Api location** blank, and **Output location** blank (no build step).
4. After the workflow succeeds, test the assigned `azurestaticapps.net` address.
5. In the Static Web App's **Custom domains** settings, add `carecompass360.com` and follow the DNS verification guidance Azure presents. Adjust DNS at your domain registrar; avoid changing existing Microsoft 365 mail DNS records.

## Before you publish
- The `Request launch updates` button opens an email addressed to `hello@carecompass360.com`; it **does not** save subscribers. Create this mailbox/alias (or change the address) first.
- If you want an actual automated signup, replace the mailto button with a consent-based newsletter form connected to your email marketing provider. Include a privacy policy before collecting/storing subscriber details on the site.
- Copy intentionally does not claim a launch date, pricing, health advice, or app availability.
- When adding actual application features, use authenticated APIs and server-side authorization, not client-side membership gates.

## Asset attribution
Visual in this file was generated with Microsoft Copilot.
