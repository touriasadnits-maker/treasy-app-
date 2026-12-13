# treasy-app-
# Treasy

A private outreach assistant for trade companies. Treasy sends automated WhatsApp and Gmail message sequences to overseas companies that buy wholesale products from China, stops as soon as a client replies, and hands the conversation to you.

It runs on your own computer or server. Your leads, Gmail token and WhatsApp credentials never leave your machine.

## How it works

```
CSV of leads  ->  Treasy scheduler  ->  Gmail API / WhatsApp Cloud API
                        |                         |
                        |  step 1, then 2, 3      |  client replies
                        v                         v
                 daily cap, hours,        reply detected -> sequence stops
                 one message/minute       lead flagged "Your turn" in dashboard
```

## Features

- Three-step sequence per lead (intro, follow-up, last note) with your own delay between steps
- Sends through your own Gmail account and the official WhatsApp Business Cloud API
- Replies are detected (Gmail polling, WhatsApp webhook) and the sequence stops automatically
- Replies that say "STOP" mark the lead as opted out
- Daily send cap, sending hours and one message per minute pacing
- Templates with `{{contact}}`, `{{company}}` and `{{me}}` variables
- CSV import with de-duplication, dashboard protected by a password
- Built-in test buttons for Gmail and WhatsApp
- No database server: data lives in a local `db.json` file

## Quick start

Requires Node.js 18 or newer.

```bash
npm install
npm run setup     # creates .env and prints your dashboard password
```

### Connect Gmail

1. In [Google Cloud Console](https://console.cloud.google.com), create a project and enable the **Gmail API**.
2. Open **OAuth consent screen** (Google Auth Platform), choose **External**, and add your own Gmail address as a test user. Add the scopes `gmail.send` and `gmail.readonly`.
3. Create **Credentials > OAuth client ID > Web application** with this redirect URI: `http://localhost:3000/auth/google/callback`
4. Put the client ID and secret in `.env` as `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`.
5. Start Treasy and click **Connect Gmail** in the dashboard.

> **Important:** while the consent screen is in **Testing** status, Google expires your authorization every 7 days. For personal use, click **Publish app** on the consent screen to move it to **In production**. Google will show an "unverified app" warning once when you connect your own account (choose Advanced, then continue). Unverified apps are capped at 100 users, which is fine for a private tool.

### Connect WhatsApp

1. At [Meta for Developers](https://developers.facebook.com), create a Business app and add the **WhatsApp** product.
2. Copy the **Phone number ID** and a **permanent access token** (create a System User token in Business Settings) into `WA_PHONE_ID` and `WA_TOKEN`.
3. Copy **App secret** (App settings > Basic) into `WA_APP_SECRET`, and choose any string for `WA_VERIFY`.
4. In WhatsApp > Message templates, create three templates (intro and two follow-ups) with two variables: `{{1}}` is the contact name and `{{2}}` is your company name. Wait for approval, then enter their names in Treasy under **Messages and settings**.
5. Expose Treasy so Meta can reach the webhook, for example `ngrok http 3000`. In WhatsApp > Configuration, set the callback URL to `https://<your-public-url>/webhook/whatsapp`, the verify token to your `WA_VERIFY`, and subscribe to **messages**.

The free Meta test number can only message recipients you add in the API Setup page. To message real clients you need your own number and a verified business.

### Run

```bash
npm start
```

Open `http://localhost:3000`, sign in with any username and your `DASH_PASS`, then:

1. **Messages and settings**: set your company name, edit the three messages, save.
2. Use **Send test email to me** and **Send WhatsApp test** to confirm both channels work.
3. **Leads**: import a CSV, then press **Start sending**.

## CSV format

```csv
company,contact,email,phone,country,channel
Acme Trading,Sarah,sarah@acme.example,,Canada,email
Souk Import,Karim,,212600000000,Morocco,whatsapp
```

Phone numbers need the country code, digits only. `channel` is optional: leads with only a phone number use WhatsApp.

## Responsible use

- Message businesses that have a real reason to hear from you. Unsolicited bulk messaging violates WhatsApp's terms and can get your number banned.
- WhatsApp requires opt-in for business-initiated messages. Use leads who gave you their number or contacted you.
- Gmail limits sending (about 500 messages per day for a regular account). Start small, around 20 to 40 per day.
- Cold email rules differ by country (CAN-SPAM, GDPR, and others). You are responsible for complying with the laws of the markets you contact.

## Security notes

- Keep `.env` and `db.json` private. Both are in `.gitignore`.
- `db.json` stores your Gmail token in plain text. Do not put it in cloud-synced folders.
- If you expose Treasy through a tunnel, the dashboard is protected by `DASH_PASS`. Use a strong one and HTTPS only.
- The WhatsApp webhook rejects any request not signed with your app secret.

## Project structure

```
server.js        API, Gmail and WhatsApp integrations, scheduler
public/          dashboard (plain HTML and JavaScript)
setup.js         creates .env with a generated password
.env.example     configuration template
```

## Roadmap

- Per-country sending windows by time zone
- Push or email alert when a lead replies
- Per-lead personalization by product category
- Optional AI-drafted replies

## License

[MIT](LICENSE)
