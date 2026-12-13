# Bulk Mail Studio

React + Express + MongoDB bulk mail app. Import `.xlsx`, `.xls`, or `.csv` recipient lists; the app reads an `Email` column or falls back to the first column. Each recipient receives a separate email, and campaign status and delivery results are stored in MongoDB.

## Configure and run

1. Create `Backend/.env` from `Backend/.env.example`. Fill in your MongoDB URI and SMTP credentials. Do not commit `.env`.
2. Install and run the API:

   ```powershell
   cd Backend
   npm install
   npm start
   ```

3. In another terminal, install and run the React app:

   ```powershell
   cd Frontend
   npm install
   npm run dev
   ```

4. Open the Vite URL printed in the frontend terminal (usually `http://localhost:5173`).

For Gmail, use `smtp.gmail.com`, port `465`, and a Gmail app password with 2-Step Verification enabled. The backend starts Node with `--use-system-ca`, so it trusts certificates in the Windows system CA store while keeping TLS verification enabled. If your antivirus, VPN, or organization proxy intercepts the connection, its CA certificate must be trusted by Windows.

For Nodemailer, you can instead set `SMTP_CA_FILE` in `Backend/.env` to the path of that trusted PEM certificate. Never use a certificate downloaded from an untrusted source.

The API accepts at most 500 recipients per request and stores up to 100 recent records in the history view. Emails are sent sequentially, one recipient at a time. This app does not include authentication; keep it on a trusted local network until admin authentication and production safeguards are added.

## API

- `GET /api/health` — service and MongoDB status
- `POST /api/mail/send` — JSON `{ "subject": "...", "body": "...", "recipients": ["name@example.com"] }`
- `GET /api/mail/history` — latest 100 campaign records
