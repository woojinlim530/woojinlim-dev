# Woojin Lim

Static portfolio for https://woojinlim.dev.

HTML, CSS, and browser JavaScript. No build step, server, or API key is required.

## Projects

Refruna, Local AI Hardware, Hul’q’umi’num’ G2P research, and a personal infrastructure lab.

Public GitHub projects reviewed on December 1, 2026: SafePath, GPT2, 354DeliveryApp (DeliDash), DFS-BFS_SIMDvsNON, Websocket_Design, and discord-music-bot-py. Exact repository links are in project-sources.json and on the page. Descriptions summarize the public README or implementation. Performance figures and RFC compliance are not independently certified.

## Preview

Open index.html in a browser, or run `python -m http.server 8000` in this directory and visit http://localhost:8000.

The font stylesheet is loaded from Google Fonts. All graphics are local SVG or CSS. The page stores a theme preference in localStorage and does not include analytics.

## Windows upload

Requires Git and GitHub CLI. Install the latter with `winget install --id GitHub.cli --exact`.

Run in PowerShell:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Upload_GitHub.ps1
```

The script signs into GitHub when required, creates or reuses woojinlim530/woojinlim-dev, clones it to your user profile's source/woojinlim-dev folder, copies the site files, commits and pushes them, enables branch-based GitHub Pages, and configures woojinlim.dev. It preserves existing repository history, does not force push, and stops if the checkout has uncommitted changes. It does not change Cloudflare DNS.

To use another repository:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Upload_GitHub.ps1 -Repository woojinlim530/woojinlim530.github.io -Checkout "$env:USERPROFILE\source\woojinlim530.github.io"
```

This updates the website files in that repository. Other files remain present.

Follow Cloudflare_DNS.txt after the upload. Once the certificate is issued, enable HTTPS using the command in that file. Future pushes to the configured source branch trigger GitHub Pages deployment.

## Editing

Edit index.html for page text and layout, style.css for styling, and app.js for project details and interactions. Keep CNAME set to woojinlim.dev. After editing, commit and push from the source checkout, or rerun the uploader with a clean checkout.
