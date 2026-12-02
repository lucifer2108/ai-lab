# ASSIST OS AI Lab

An opt-in collection of local-first tools for AI-assisted development, browser research, workflow automation, marketing, e-commerce, YouTube production, and social publishing. Ollama, Open WebUI, and n8n already run in the existing ASSIST OS environment; this extension reuses them instead of starting duplicates.

## Installed local development tools

The AI Lab Python tools use their own virtual environment so they do not change ASSIST OS dependencies:

```powershell
py -3.12 -m venv ai-lab\.venv
ai-lab\.venv\Scripts\python.exe -m pip install --upgrade pip
ai-lab\.venv\Scripts\python.exe -m pip install -r ai-lab\requirements.txt
ai-lab\.venv\Scripts\python.exe -m playwright install chromium
```

The installed packages provide Scrapy, Crawl4AI, Playwright, Browser Use, PyAutoGUI, and Whisper. Whisper downloads a speech model on first transcription. FFmpeg must be on `PATH` for Whisper and media processing.

The Continue VS Code extension is configured by [`.continue/config.yaml`](../.continue/config.yaml) to use the already-installed local `qwen2.5-coder:3b` Ollama model.

On Windows, install the editor extension and media applications with:

```powershell
code --install-extension Continue.continue
winget install --id Gyan.FFmpeg.Shared --exact
winget install --id KDE.Kdenlive --exact
```

Restart VS Code and its terminals after FFmpeg's installer updates `PATH`.

Ollama, `qwen2.5-coder:3b`, `nomic-embed-text`, Open WebUI, and n8n are already installed in this ASSIST OS environment. On a new machine, install Ollama from its official project and pull the models you have enough memory and disk space to run.

## Start the local services

Requirements: Docker Desktop with Compose. From the repository root in PowerShell:

```powershell
if (-not (Test-Path ai-lab\.env)) { Copy-Item ai-lab\.env.example ai-lab\.env }
```

Edit `ai-lab\.env` and replace the example token with a random value. Do not commit `.env`. Then start the browser research services:

```powershell
docker compose --env-file ai-lab\.env -f ai-lab\compose.yml --profile research up -d
```

### AI Lab dashboard

Start the local dashboard with:

```powershell
docker compose --env-file ai-lab\.env -f ai-lab\compose.yml --profile dashboard up -d
```

The dashboard uses [Homepage](https://github.com/gethomepage/homepage), configured with local links in `ai-lab\homepage`. Open <http://127.0.0.1:8088> for links to the AI Lab apps. Homepage does not start those apps; start each app using its existing profile or development command below. The dashboard binds to loopback and does not mount the Docker socket. Stop it with the same Compose command and `down`.

Local URLs:

- AI Lab dashboard: <http://127.0.0.1:8088>
- Website change monitor: <http://127.0.0.1:5000>
- Browserless browser endpoint: <http://127.0.0.1:3333> (requires the configured token)
- n8n workflow editor: <http://127.0.0.1:5678> (provided by the existing ASSIST OS stack)

Stop the services with the same Compose command and `down`. Persistent service state is stored in Docker volumes.

## Marketing, analytics, commerce, and social services

The separate business Compose file keeps these larger applications out of the default stack. Their images and local-only secrets are prepared; start the profile you need:

```powershell
docker compose --env-file ai-lab\.env -f ai-lab\business.compose.yml --profile marketing up -d
docker compose --env-file ai-lab\.env -f ai-lab\business.compose.yml --profile analytics up -d
docker compose --env-file ai-lab\.env -f ai-lab\business.compose.yml --profile commerce up -d
docker compose --env-file ai-lab\.env -f ai-lab\business.compose.yml --profile social up -d
```

The business profiles are currently running in this setup. Avoid running every profile at once on a 16 GB machine; for normal use, start only the profile you need and stop it with the same command plus `down`. Docker volumes preserve local data.

- Mautic: <http://127.0.0.1:18081> (finish the first-run setup; email delivery is not configured)
- Matomo: <http://127.0.0.1:18082> (finish the database and site setup)
- WooCommerce: <http://127.0.0.1:18083> (WordPress and the WooCommerce plugin are installed; admin username is `assistadmin`, password is in the ignored `ai-lab\.env`)
- Postiz: <http://127.0.0.1:14007> (create a local account, then configure platform OAuth only when ready)

No campaign, post, payment, or external account is configured or triggered by starting these services.

### Medusa store

The `medusa` profile provides an isolated PostgreSQL database on `127.0.0.1:15432`. A Medusa backend and storefront have been scaffolded in `ai-lab\apps\medusa-store` and built successfully. Start them from the repository root in separate PowerShell terminals:

```powershell
Set-Location ai-lab\apps\medusa-store
npm.cmd run backend:dev
```

```powershell
Set-Location ai-lab\apps\medusa-store
npm.cmd run storefront:dev
```

The backend uses the local database; the storefront is available at <http://localhost:8000> and the Medusa admin at <http://localhost:9000/app>. For a new setup, start the database and scaffold the project with:

```powershell
docker compose --env-file ai-lab\.env -f ai-lab\business.compose.yml --profile medusa up -d medusa-db
npx.cmd --yes create-medusa-app@latest medusa-store --directory-path ai-lab\apps --with-nextjs-starter --use-npm --db-url "postgres://medusa:$((Get-Content ai-lab\.env -Raw | ConvertFrom-StringData).MEDUSA_DB_PASSWORD)@127.0.0.1:15432/medusa" --no-browser
```

Review generated environment files and keep them local. No payment provider is configured.

## Tool choices by job

The local Python and media tools above are installed separately; Docker services are listed with their profile. For every project, check its license, current installation guide, and external-service terms before use.

| Job | Open-source starting point | Notes |
|---|---|---|
| Local models and chat | [Ollama](https://github.com/ollama/ollama), [Open WebUI](https://github.com/open-webui/open-webui) | Already installed and running in the ASSIST OS environment. |
| Coding assistant | [Continue](https://github.com/continuedev/continue) | VS Code extension configured to use local Ollama. |
| Website crawling | [Scrapy](https://github.com/scrapy/scrapy), [Crawl4AI](https://github.com/unclecode/crawl4ai) | Installed in the AI Lab Python environment. Crawl only authorized sites and follow terms and rate limits. |
| Browser automation | [Playwright](https://github.com/microsoft/playwright), [Browser Use](https://github.com/browser-use/browser-use) | Installed in the AI Lab Python environment. Use test accounts and review actions before submissions. |
| Desktop/computer automation | [PyAutoGUI](https://github.com/asweigart/pyautogui) | Installed in the AI Lab Python environment; require approval before destructive or external actions. |
| Workflow automation | [n8n](https://github.com/n8n-io/n8n) | Already running in the ASSIST OS stack at port 5678. |
| Change monitoring | [changedetection.io](https://github.com/dgtlmoon/changedetection.io) | Included in the `research` profile; configure monitored URLs responsibly. |
| Marketing automation | [Mautic](https://github.com/mautic/mautic) | Included in the `marketing` profile; configure email delivery only when ready to send reviewed, consent-based campaigns. |
| Website analytics | [Matomo](https://github.com/matomo-org/matomo) | Included in the `analytics` profile; configure privacy and consent controls before tracking real visitors. |
| E-commerce | [WooCommerce](https://github.com/woocommerce/woocommerce), [Medusa](https://github.com/medusajs/medusa) | WooCommerce is included in `commerce`; Medusa has a local scaffold/database setup. Payment, tax, shipping, and production security remain unconfigured. |
| YouTube production | [Whisper](https://github.com/openai/whisper), [FFmpeg](https://github.com/FFmpeg/FFmpeg), [Kdenlive](https://github.com/KDE/kdenlive) | Whisper is in the AI Lab Python environment; FFmpeg and Kdenlive are installed on Windows. Review rights, music, and generated content. |
| Social publishing | [Postiz](https://github.com/gitroomhq/postiz-app) | Included in the `social` profile; connect platform OAuth only when ready to publish with human review. |

## Operational safety

- Services in the Compose file bind to loopback; do not expose them directly to the internet.
- The browser endpoint can interact with websites. Use a dedicated browser profile without personal sessions and restrict browsing to approved sites.
- Never put provider tokens, passwords, customer exports, or store secrets in source control or prompts.
- Keep human approval for posting, messaging, purchases, payments, account changes, and production deployments.
- Prefer official APIs and documented export methods over automating login-protected pages. Respect platform policies, privacy laws, consent, and rate limits.
- Before enabling a marketing or commerce integration, secure it with unique credentials, backups, updates, and appropriate access controls.
- Business services are opt-in and localhost-only. Configure each app before using real customer data, sending campaigns, accepting orders, or publishing.
