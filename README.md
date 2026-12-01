# School Fee Register

A free, self-hosted register for small schools and coaching institutes: student records with photos, monthly fees, marks, ID cards and birthday cards. It keeps student records, tracks monthly fees, shows who owes what, sends fee reminders on WhatsApp in English or Hindi, and makes PDF receipts.

There are two ways to run it, with the same app either way:
- **Online, on Cloudflare (free):** use it from any phone, anywhere. See [docs/DEPLOY-CLOUDFLARE.md](docs/DEPLOY-CLOUDFLARE.md).
- **On one laptop:** nothing to install except Python. Phones on the same Wi‑Fi can use it too.

![Dashboard](docs/screenshots/dashboard.png)

<p align="center">
  <img src="docs/screenshots/pending-mobile.png" width="260" alt="Pending fees on a phone">
  &nbsp;&nbsp;
  <img src="docs/screenshots/student-mobile.png" width="260" alt="Student fee details on a phone">
  &nbsp;&nbsp;
  <img src="docs/screenshots/receipt.png" width="260" alt="PDF fee receipt">
</p>

> All names and numbers in the screenshots are made-up demo data.

## Features

- **Students:** a Student ID (year of admission + 4 digits, e.g. 2026-0001), registration details (father, mother, DOB, blood group, school, contacts, address), photos taken on the phone, and Reg. no. Import straight from a Google Form / Excel sheet (.xlsx or CSV); students already in the register are skipped. Mark students who leave; their history is kept.
- **Fees:** class fee or a custom fee per student, monthly/quarterly/yearly collection, **half-fee or no-fee months** (e.g. May–June), a custom fee or a break for any single month, payments linked to one or several months (advance fees) or cleared oldest-first, editable payments (amount, date, cash/online), previous dues, mid-session admissions, leave-and-return, new-session carry-forward.
- **Pending fees and WhatsApp reminders** in English or Hindi, one tap per parent.
- **Receipts (PDF):** month-by-month table with dates and modes, total received, balance, amount in words, your logo at the top and a picture (e.g. payment QR codes) at the bottom. Download one, or a whole period as one PDF.
- **Weekly tests:** pick a class and subject to get a grid (students × tests), add a column per test, type marks, see averages, and send each parent their child's result on WhatsApp. **School exam marks** (FA 1–4, Half Yearly, Final) are stored per subject for records.
- **ID cards:** real card size (85.6 × 54 mm) with photo, blood group and validity date; one card as PNG/PDF, or a whole class on A4 sheets (10 per page) to print and cut.
- **Birthdays:** today and upcoming, a printable/shareable birthday card with the student's photo, and a WhatsApp wish.
- **Dashboard:** collected vs pending, collection by month, pending by class, today's birthdays.
- **Backups:** full backup/restore file (students, payments, marks, tests, photos, settings), CSV export for Excel, and daily database backups in the laptop version.
- **Runs anywhere:** online on Cloudflare (free) or on one laptop with phones over Wi‑Fi. PIN-protected; data stays in your own account or on your own laptop.

## Quick start: online (Cloudflare)

1. Connect this repo in **Cloudflare → Workers & Pages → Create → Import a repository**. Leave the build command empty. The deploy command is `npx wrangler deploy`.
2. Add a secret named **`REGISTER_PIN`** under **Settings → Variables and Secrets**.
3. Deploy. The D1 database is created automatically on the first deploy.

Full steps: **[docs/DEPLOY-CLOUDFLARE.md](docs/DEPLOY-CLOUDFLARE.md)**

## Quick start: laptop

**Requirements:** Python 3.8 or newer. No packages to install.

```bash
git clone https://github.com/Prakhar1502/school_project.git
cd school_project
python server.py
```

On Windows, you can instead double-click **`start-windows.bat`**. On Mac or Linux, run **`./start-mac-linux.sh`**.

On first start you choose a PIN. The register then opens at <http://localhost:8000>. To use it on a phone, open **Settings → Use on your phone** and scan the QR code. The phone must be on the same Wi‑Fi.

```text
python server.py --port 8001     use another port
python server.py --no-browser    don't open the browser on start
python server.py --reset-pin     choose a new PIN (signs out every device)
```

For a step-by-step guide written for school staff (installing Python, phone setup, auto-start, backups, receipts), see **[docs/USER-GUIDE.md](docs/USER-GUIDE.md)**.

## How fees are calculated

- The session starts in a chosen month (April by default) and runs for 12 months.
- A month's fee counts as due from the chosen **due day** (default: the 10th). With quarterly collection, a whole quarter becomes due at its start.
- Payments clear **previous dues** first, then **one-time charges**, then months in order, oldest first. A partly paid month shows as "part".
- A student who joined mid-session is only charged from their joining month.
- **Start new session** turns the whole year's unpaid amount into next year's previous dues. Advance payments carry over as credit.

## How it works

```
index.html        the whole app: plain HTML, CSS and JavaScript, no build step, no framework
server.py         laptop backend, Python standard library only: HTTP server, SQLite, PIN sign-in, daily backups
worker/index.js   online backend for Cloudflare Workers: the same API, stored in D1
wrangler.jsonc    Cloudflare settings (Worker, static files, D1 binding)
data/          created on first run, never committed (see .gitignore)
  fees.db      SQLite database: students (one JSON document each, with their payments) and settings
  backups/     fees-YYYY-MM-DD.db, one per day
```

- **API:** `GET /api/state` (students, settings and weekly tests, with a revision number so polling is cheap), `PUT/PATCH/DELETE /api/students/<id>`, `PUT/DELETE /api/docs/tests/<id>`, `GET/PUT/DELETE /api/blobs/<key>` (photos, logo, receipt picture — fetched on demand so syncing stays light), `PUT /api/settings`, `POST /api/login`, `POST /api/logout`, `GET /api/info`.
- **Two backends, one API:** `server.py` (laptop, SQLite file) and `worker/index.js` (Cloudflare, D1) answer the same requests, so `index.html` doesn't need to know which one it's talking to.
- **Sync:** every open device polls about every 6 seconds and whenever it comes back into view, so the laptop and phones stay in step.
- **Security:** the PIN is stored as a salted PBKDF2 hash. Sign-in tokens are HttpOnly cookies, stored hashed. Wrong PINs are rate-limited. Requests from other websites are refused (Origin check). The server only listens on your local network.
- **Receipts, ID cards and birthday cards** are drawn on a `<canvas>`, so any script, including Hindi, renders correctly. They're written into a PDF by a tiny built-in writer, with no PDF library.
- **WhatsApp:** reminders use `wa.me` links, which pre-type the message. WhatsApp doesn't allow websites to attach files, so receipts are downloaded and attached in the chat. Where the browser supports file sharing (for example on `localhost`), a **Share PDF** button appears.
- `index.html` can also run as a Claude artifact, using its built-in storage. When it's served by `server.py`, it uses the local API.

## Limitations

- **Laptop version:** the laptop must be on, with the server running, and phones connect only over the same Wi‑Fi. For access from anywhere, use the Cloudflare version.
- The laptop and Cloudflare versions keep separate data. Pick one for real records.
- Reminders are sent one tap per parent. Fully automatic WhatsApp messages need the paid WhatsApp Business API.
- Built for a single school with up to a few thousand students.

## Contributing

Issues and pull requests are welcome. Please keep the project dependency-free (Python standard library, one HTML file), so it stays easy to run on any school laptop.

## License

[MIT](LICENSE)
