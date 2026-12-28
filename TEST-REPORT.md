# Test report

## Automated coverage added

`npm test` includes the existing API CRUD, pagination, and malformed-JSON checks, plus focused coverage for:

- Valid application persistence without echoing applicant personal data in the response.
- Rejection of invalid field values, unknown fields, unsafe URL schemes, and missing internship IDs.
- Security response headers and the application-specific rate limit.
- SQL-looking applicant input remaining data rather than executable SQL.

## Execution status

- **Automated tests: not run.** This workspace currently has no Node.js or npm executable available, so `npm test` cannot execute here. Install Node.js 20+ and dependencies with `npm install`, then run `npm test`.
- **Browser smoke check: partial.** The static page loaded and its JavaScript executed in the integrated browser; opening it as a `file://` URL correctly showed the visible API-failure/retry state. A file URL cannot make same-origin API requests, so this is not an end-to-end integration test.

No test-pass claim is made until the Node test suite is run against the integrated project.
