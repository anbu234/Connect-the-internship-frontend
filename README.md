# Launchpad internship board

An integrated, beginner-friendly internship board and API built with Express and SQLite. The page loads internship records from the API, supports search and arrangement filters, and submits applications through a validated API endpoint.

## Requirements and setup

- Node.js 20 or later
- npm

From this folder:

```sh
npm install
npm run seed
npm start
```

Open [http://localhost:3000](http://localhost:3000). The SQLite database is created at `data/internships.sqlite`; seed records are fictional. To avoid duplicates, seed a fresh database once. Set `DATABASE_PATH` or `PORT` before starting to use a different file or port.

Run the automated API tests with:

```sh
npm test
```

## API

- `GET /api/health` — health check
- `GET /api/internships?page=1&limit=10` — paginated internships; `limit` is capped at 100
- `GET /api/internships/:id` — one internship
- `POST /api/internships` — create an internship
- `PUT /api/internships/:id` — replace an internship
- `DELETE /api/internships/:id` — delete an internship
- `POST /api/applications` — submit an application

Application request:

```json
{
  "internshipId": 1,
  "name": "Riley Example",
  "email": "riley@example.test",
  "portfolioUrl": "https://example.test/work",
  "coverLetter": "I am excited to learn with your team."
}
```

`internshipId`, `name`, and `email` are required. The portfolio URL and cover letter are optional. The API validates all input on the server and returns `400 VALIDATION_ERROR` with field details for invalid data. Successful submissions return an application ID and timestamp, not the applicant's personal data. Applicant records are stored in SQLite and are not exposed through a read endpoint.

API errors use `{ "error": { "code": "...", "message": "...", "details": [] } }`; `details` appears for validation errors. The service limits JSON bodies to 32 KiB.

## Security checklist

- [x] Server-side field, type, length, email, and HTTP(S) URL validation; reject unknown fields.
- [x] Parameterized SQL for reads and writes, including application submissions.
- [x] API request limits: 100 requests per IP per 15 minutes; application submissions additionally limited to 5 per IP per 15 minutes.
- [x] Content Security Policy, frame/content-type protections, Referrer-Policy, and restrictive Permissions-Policy.
- [x] Disable Express's `X-Powered-By`; no permissive cross-origin access is enabled.
- [x] Escape listing content in the browser and display validation feedback as text.
- [ ] Before production: serve over HTTPS, use a shared rate-limit store for multiple instances, and protect the database with restricted access, encryption, and an approved retention/deletion process for applicant records.

## Test report

See [TEST-REPORT.md](./TEST-REPORT.md) for the automated coverage and the validation status for this workspace.
