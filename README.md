# Express Site

A small Express.js website with a plain text root page and two HTML page routes. The application runs on port `3000` and uses a static file directory named `public`.

## Prerequisites

- Node.js
- npm

## Setup

1. Clone or download the repository.
2. Install the dependency:

   ```bash
   npm install
   ```

3. Start the server:

   ```bash
   node app.js
   ```

4. Open `http://localhost:3000`.

## Routes

| Method | Path | Response |
| --- | --- | --- |
| `GET` | `/` | Plain text: `Hello World!` |
| `GET` | `/home` | Serves `home.html` |
| `GET` | `/about` | Attempts to serve `about.html` |

Static assets are configured to be served from `public/`.

## Manual smoke test

Install the dependency if you have not already, then start the server from the repository directory:

```bash
npm install
node app.js
```

Wait for the `Example app listening on port 3000` message. In a browser or a second terminal, check the routes:

```bash
curl -i http://localhost:3000/
curl -i http://localhost:3000/home
curl -i http://localhost:3000/about
```

Expect `/` to return `200` with `Hello World!`, and `/home` to return the `home.html` page. `/about` is registered, but `about.html` is missing, so it returns an error instead of a page. In PowerShell, use `curl.exe` in place of `curl`. Stop the server with `Ctrl+C` when finished. There is no `start` script, and the `test` script is only a placeholder that exits with an error.

## Limitations

- `about.html` is not present, so `/about` cannot currently serve the page.
- The `public/` directory is not present, so the stylesheet `styles.css` and image `image.jpg` referenced by `home.html` are not available.
- There is no `start` script, and the `test` script is a placeholder that exits with an error. Run the app directly with `node app.js`.
- The server uses a fixed port (`3000`) and has no environment-variable configuration.
- No database, authentication, form handling, API, or persistent storage is implemented.
