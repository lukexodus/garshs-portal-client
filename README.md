# Student Portal — client (GARSHS)

The React front end for a Philippine public high school's portal: attendance, grades,
inventory with QR labels, class sections, a small class feed, and separate student and admin
views. It talks to [`garshs-portal-api`](../garshs-portal-api) over JSON and holds nothing but
a token of its own.

**Status:** no longer in production. Written in 2023, hand-coded, kept public as a reference.
This repository is the client half of a three-repository system; the API and the earlier
Poblacion build are the other two.

## Stack

React 18 · Vite 4 · React Router · axios · TailwindCSS (with PostCSS) · Lexical for rich-text
posts · FullCalendar for events · html5-qrcode for inventory labels · ExcelJS for exports.

`package.json` also lists `katex`, which nothing imports; it is left as it was rather than
quietly dropped.

## Quick start

```bash
npm install
npm run dev      # Vite dev server, 5173 by default
npm run build    # production build into dist/
npm run preview  # serve the built output
```

Or build the image, which compiles and serves the app behind nginx:

```bash
docker build -t portal-client --build-arg VITE_API_URL=http://localhost:5000 .
docker run -p 8080:80 portal-client
```

`VITE_API_URL` has to be a build argument rather than a runtime variable: Vite replaces
`import.meta.env` at compile time. `nginx.conf` answers unknown paths with `index.html`, which
the client-side router needs.

The API must be running separately; see its README for the `docker compose` route. Point this
client at it with `VITE_API_URL` (defaults to `http://localhost:5000`).

## Configuration

`src/config/config.js` is committed and reads from the environment at build time:

| Variable | Purpose | Default |
| --- | --- | --- |
| `VITE_API_URL` | Base URL of the API | `http://localhost:5000` |
| `VITE_RECAPTCHA_SITE_KEY` | Public reCAPTCHA site key | empty |

Only public keys belong here. The reCAPTCHA *secret* lives on the API as
`RECAPTCHA_SECRET_KEY` and is never shipped to the browser — a point the security postmortem
in the API repository is explicit about.

## How authentication works

`POST /api/v1/users/login` answers with a token that already carries its scheme, i.e. the
string begins `Bearer `. The axios request interceptor in `App.jsx` sets that string straight
into the `Authorization` header, which is exactly what the API's
`ExtractJwt.fromAuthHeaderAsBearerToken()` expects. Do not add a second `Bearer` prefix.

The token and its expiry live in `localStorage`. `RequireAuth` sends an unauthenticated
visitor to `/auth` and remembers where they were going.

| Route | Access |
| --- | --- |
| `/auth`, `/user/reset-password` | public |
| `/about`, `/privacy-policy`, `/terms-of-use`, `/contact` | public |
| `/`, `/dashboard/**` | requires a session |

`/` is the class feed, so it is guarded. Posts are authored by staff (`POST /posts` requires
an admin), but each post carries student comments, and the API answers those reads only to a
signed-in caller. Before that was true the client would render an empty feed to a visitor;
now the visitor is sent to `/auth` instead.

## About `public/`

`public/` is in `.gitignore` and is **not** part of this repository — the deployment supplies
it. Stylesheets reference `../public/images/...`, which Vite leaves alone at build time and
the browser resolves at runtime, so a fresh clone builds fine and shows those images as
missing. The two sample images used by the rich-text editor's "Sample" button live in
`src/assets/samples/` precisely because they must survive a clone.

## Tests

This repository has no test suite. The behaviour worth protecting sits behind the API — token
signing, access policy, and the HTTP contract — and is tested there with `node:test` and
`supertest`, including a `mongo:7` service in CI. A build check runs here on every push
(`.github/workflows/build.yml`, Node 20 and 22).

## Known limitations

- No linter or formatter is configured; the code predates any house style.
- The API writes uploads to absolute paths under `/var/www/garshs.com/`, so uploading
  attachments from a different deployment root will not work without editing the API.
- Dates and copy assume one school year and one locale.
