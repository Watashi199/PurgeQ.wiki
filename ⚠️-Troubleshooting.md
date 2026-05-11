| Symptom | Likely cause |
|---|---|
| Popup says "Could not reach API" | Server not running, or no host permission — open Settings → Save again, accept the prompt |
| Failed to fetch when banning | Same, or your browser is blocking HTTP from an HTTPS page; use the LAN IP that matches the API |
| Banned players not highlighted on FACEIT | Hard-refresh the FACEIT tab (Ctrl+F5) — the content script attaches at `document_end` |
| `Set a default author` error after clicking Ban | Open the popup → Settings → fill **Default author** and save |
| `chrome.permissions.request: must be called during a user gesture` | Outdated build — run `npm run build` and reload the extension |
| `npm run build` fails | `npm install` again, the lockfile may need refreshing |
| Docker says port 8000 is busy | Edit `API_PORT` in `.env` |
| Old DB without migrations | `docker compose run --rm api alembic stamp 001_initial_schema && docker compose run --rm api alembic upgrade head` |
