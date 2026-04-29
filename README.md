# Borigaram Agriculture Technical College Portal

This package turns the existing HTML prototype into a real working website skeleton with:

- Express backend API
- SQLite database
- Login with JWT
- Admin staff account creation using any active individual email address
- Student, staff, fee, module, result and announcement APIs
- Static frontend served from `/public/index.html`

## Run locally

```bash
cd borigaram-real-website
cp .env.example .env
npm install
npm run init-db
npm start
```

Open: `http://localhost:3000`

Default admin:

- Username: `admin@borigaram.ac.tz`
- Password: `admin123`

Default tutor:

- Username: `tutor1@borigaram.ac.tz`
- Password: `staff123`

Default student:

- Username: `NS2848/0080/2021`
- Password: `student123`

## Launch mode: use any active email

The backend now creates staff login accounts using any active email address, such as Gmail, Yahoo, Outlook, or another organization email. This means tutors and staff can sign in with their existing email addresses while the college prepares official `@borigaram.ac.tz` mailboxes.

Later, when the domain mail server is ready, connect Google Workspace, Zoho, Microsoft 365, cPanel email, or another provider in `backend/mailbox-provider.js` and start creating official institutional emails.

## Deploy publicly

1. Buy or control the domain `borigaram.ac.tz`.
2. Point DNS A record to your hosting server.
3. Upload this project to VPS/cPanel/Render/Railway/Fly.io.
4. Set environment variables from `.env.example`.
5. Run `npm install`, `npm run init-db`, and `npm start`.
6. Put Nginx/Apache in front with HTTPS.
