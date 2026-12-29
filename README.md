# ResuMatch AI

A polished resume review workspace built with HTML, CSS, vanilla JavaScript, Node.js, Express, and MongoDB Atlas.

## What’s included

- Account sign-up and sign-in with bcrypt password hashing and signed bearer tokens
- Resume intake by pasted text or PDF, DOCX, and TXT upload (5 MB limit)
- Target-role comparison with matched and missing skill terms
- ATS readiness view with contact, section, and achievement checks
- Resume studio with a summary draft and experience prompts
- Private saved review history in MongoDB
- Responsive layouts, reduced-motion support, upload drag-and-drop, and downloadable text reports

## Run locally

1. Install Node.js 20 or later and create a MongoDB Atlas account and cluster.
2. In Atlas, open **Database Access** and create a database user with read/write access to a database named `resumatch`. This is a separate username/password from your Atlas login. In **Network Access**, add the public IP address of the computer running the app. Avoid `0.0.0.0/0` except for a brief, controlled diagnostic.
3. In Atlas, choose **Connect → Drivers → Node.js**, copy the connection string, replace the username/password placeholders, and keep `/resumatch` as the database name. URL-encode reserved characters in the database password (for example `@` becomes `%40`).
4. From this folder, install dependencies:

   ```sh
   npm install
   ```

5. Copy `.env.example` to `.env` (PowerShell: `Copy-Item .env.example .env`). Set `MONGODB_URI` to the Atlas string and generate a private signing key with `node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"`. Put that output in `JWT_SECRET`.
6. Configure SMTP delivery using the SMTP host, port, username, password/app password, and a sender address authorized by your email provider. Port 587 generally uses `SMTP_SECURE=false`; port 465 uses `true`. Do not use a normal mailbox password unless your provider specifically supports it. Keep `.env` private; it is git-ignored. `.env.example` contains names and formats only, never working credentials.
7. Check both external connections and credentials:

   ```sh
   npm run setup:check
   ```

   The check connects to Atlas and authenticates to the SMTP server. It does not send an email. If Atlas connection fails, check the URI, database-user password, and Atlas IP allowlist. If SMTP fails, check the provider's SMTP credentials, port/security mode, and sender authorization.

8. Start the server:

   ```sh
   npm start
   ```

9. Open [http://localhost:3000](http://localhost:3000), create an account, enter the passcode sent to your email, and start a review. The server exits with a clear message if required settings are missing or still placeholders.

The app serves its frontend and API from the same origin. It does not need a separate frontend server. `npm run dev` starts the same app with Nodemon auto-reload.

Email verification uses a cryptographically generated six-digit code. The stored value is HMAC-hashed, expires after 10 minutes by default, works once, and is limited to five failed entries. Resends have a one-minute cooldown and a five-per-day per-account limit, with additional IP-based rate limits. Set `VERIFICATION_CODE_TTL_MINUTES` to a value from 5 to 30 to adjust the expiry. SMTP delivery must be configured before sign-up; if a provider temporarily fails, the account remains unverified and the screen offers a resend option.

The app sends mail through Nodemailer’s SMTP transport. See the [Nodemailer SMTP guide](https://nodemailer.com/smtp) for provider-specific connection settings. Email sending cannot be fully enabled until you supply credentials from your own Atlas and SMTP accounts; those credentials are intentionally not included in this project.

## How the scores work

The included analysis engine is deterministic and self-contained. It compares recognized skill terms and job-description keywords with the resume text, then checks for basic resume structure, contact details, action verbs, and quantified outcomes. The scores are explainable directional signals; they are not a prediction of hiring outcomes. No outside AI service is called, and no API key is required. Review every generated suggestion and only use claims that accurately describe your experience.

PDF/DOCX text extraction happens in memory. The extracted resume text and review result are saved to MongoDB under the signed-in account; original uploaded files are not retained.

## Before production deployment

- Use HTTPS and a production-grade secret manager for `JWT_SECRET` and `MONGODB_URI`.
- Consider moving bearer-token storage from browser local storage to secure, HttpOnly cookies with CSRF protection.
- Add account recovery, data export/deletion, monitoring, backups, and a privacy notice appropriate to your users and jurisdiction.
- Review MongoDB Atlas access rules and database privileges; do not expose a cluster broadly to the public internet.
- Add an external language-model provider only if desired, with explicit handling for resume data, retention, user consent, and provider credentials.

## Main files

- `public/index.html` — sign-in, workspace, screening form, and result views
- `public/css/styles.css` — responsive design system and motion
- `public/js/app.js` — client-side interactions and API calls
- `server/routes/auth.js` — account endpoints
- `server/routes/analyses.js` — resume intake and review history
- `server/services/analyze.js` — transparent keyword and structure scoring
- `server/models/` — MongoDB user and analysis records
