# AI Scouter

AI Scouter recommends an AI product based on the work someone is trying to do. It weighs the task type, priorities, budget preference, and keywords in the brief. It also includes saved tools, side-by-side comparison, curated stacks, reusable workflows, use cases, skills, updates, and resources.

Raptolio's catalog ranking runs in the browser, so tool picks appear without waiting for a network response. Written search analyses and chat replies come from a real server-side AI connection; the browser does not substitute a canned answer when that connection is missing. Five selectable Raptolio profiles—Spark, Max, Ultra, Magnesium, and Raptor Signature—apply different instructions and depth settings to the connected provider model. Optional accounts sync saved tools, appearance preferences, and workflow blueprints between devices. Passwords are salted and hashed, login sessions use HttpOnly cookies, and production account data lives in PostgreSQL.

## Run locally

```bash
npm run build
npm start
```

Then open `http://localhost:8080`.

Local accounts use temporary memory storage unless `DATABASE_URL` is set. They disappear when the local server restarts; this keeps local setup simple while production uses persistent PostgreSQL.

## Validate

```bash
npm test
node scripts/test-auth.mjs
```

## Deploy to Render

The included `render.yaml` describes both the Node Web Service and a PostgreSQL database.

1. Push this folder to GitHub.
2. In Render, choose **New → Blueprint**, connect the repository, and apply `render.yaml`. This creates or updates `ai-scouter` and connects `ai-scouter-db` through `DATABASE_URL`.
3. If keeping an existing manually-created Web Service, create a Render PostgreSQL database separately, then add its internal database URL as the service's `DATABASE_URL` environment variable.
4. Confirm `https://your-service.onrender.com/api/health` returns `{"ok":true,"database":"postgres","accounts":"ready"}` before inviting users to register.
5. For a custom domain, open **Settings → Custom Domains**, add the domain, copy Render's DNS records into your registrar, and verify it in Render.

The site is served by a small Node web server. Real Raptolio answers require a compatible AI provider. In Render, open the Web Service, choose **Environment**, and add:

- `OPENAI_API_KEY` — the secret provider key (required).
- `AI_MODEL` — optional provider model ID; defaults to `gpt-4.1-mini`.
- `AI_API_URL` — optional compatible endpoint; the default is OpenAI's Responses API.
- `RAPTOLIO_SPARK_MODEL`, `RAPTOLIO_MAX_MODEL`, `RAPTOLIO_ULTRA_MODEL`, `MAGNESIUM_MODEL`, and `RAPTOR_SIGNATURE_MODEL` — optional per-profile model overrides. Each falls back to `AI_MODEL`.

The key is read only by `scripts/serve.mjs` and must never be added to browser JavaScript, committed to Git, or pasted into a public chat. Without a key, the catalog ranking still works, but the interface clearly reports that real AI answers are not connected instead of displaying a repeated template.

## Account behavior

- Usernames are 3–24 characters; passwords are 8–72 characters.
- **Remember me** creates a 30-day login. Otherwise the cookie expires with the browser session and the server session expires after 12 hours.
- A signed-in account syncs saved tools, themes/settings, and workflow blueprints.
- Profile settings support a display name plus initials, emoji, or a small uploaded image.
- Account deletion requires both the current password and typing `DELETE`, then removes the user, sessions, profile, and synced app data.

## Updating recommendations

Tool profiles live in `src/app.js`. Keep descriptions directional and re-check product capabilities before making major changes; AI products and plans change frequently.
