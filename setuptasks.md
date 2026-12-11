# New Group — Launch Checklist (`open-clubhouse`)

## 1. Create Repo & Local Setup
- [ ] Clone `djrow/open-clubhouse` (or click **Use this template** on GitHub) into `new-group`:
  ```powershell
  git clone https://github.com/djrow/open-clubhouse.git new-group
  cd new-group
  npm install
  ```
- [ ] Run the template onboarding wizard:
  ```powershell
  npm run setup -- --init-template
  ```
- [ ] Edit `site.config.js` with **New Group** identity (`COMMUNITY_NAME: 'New Group'`, `SITE_TITLE: 'New Group'`, `SITE_DESCRIPTION`, and any desired `FEATURE_*` flags).
- [ ] *(Optional)* Add custom styles in `public/css/custom.css`, copy overrides in `public/i18n/custom.json`, and replace `public/logo.svg` / `public/icons/`.

## 2. Cloudflare Account & D1 Databases (`drwebsitecreation@gmail.com`)
- [ ] Switch Wrangler to `drwebsitecreation@gmail.com` and verify:
  ```powershell
  npx wrangler logout
  npx wrangler login
  npx wrangler whoami
  ```
- [ ] Create the two D1 databases:
  ```powershell
  npx wrangler d1 create new-group-db
  npx wrangler d1 create new-group-chat-db
  ```
- [ ] Update `wrangler.toml`:
  - Set `name = "new-group"`
  - Set `COMMUNITY_NAME = "New Group"` and `APP_NAME = "New Group"`
  - Set `PUBLIC_ORIGIN = "https://new-group.pages.dev"` (leave `LOCK_PREVIEW_ORIGIN` unset)
  - Paste the two returned `database_id` values into `DB` and `CHAT_DB`
  - Set `STORAGE_PROVIDER = "gdrive"` (or `"r2"`) and `MAIL_PROVIDER = "mock"` (or `"brevo"` / `"resend"`)

## 3. Deploy & Configure Secrets
- [ ] Deploy to Cloudflare Pages:
  ```powershell
  npx wrangler pages deploy public --project-name new-group --branch main
  ```
- [ ] In Cloudflare Dashboard (`drwebsitecreation@gmail.com`) → **Workers & Pages → `new-group` → Settings → Environment variables**, add the generated secrets from `.env`:
  - `SESSION_SECRET`
  - `WAIVER_SIGNING_SECRET`
  - `INVITE_SECRET`
  - `CRON_SECRET`
  - *(If using real email)* `BREVO_API_KEY` or `RESEND_API_KEY` + `FROM_EMAIL`
  - *(If using Google Drive media)* `GDRIVE_CLIENT_ID`, `GDRIVE_CLIENT_SECRET`, `GDRIVE_REFRESH_TOKEN`, `GDRIVE_FOLDER_ID`

## 4. Smoke-Test Live Site
- [ ] Open `https://new-group.pages.dev` and confirm **New Group** title, branding, and navigation load cleanly.
- [ ] Sign in as Admin and create a test event + RSVP.
- [ ] Check browser DevTools Console (F12) for 0 errors.