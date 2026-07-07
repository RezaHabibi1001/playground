# API Tester

A lightweight, single-file REST API client built with vanilla HTML, CSS, and JavaScript. No dependencies, no build tools — just open and use.

## Features

- **HTTP methods**: GET, POST, PUT, PATCH, DELETE
- **Custom headers**: dynamically add/remove header rows (pre-populated with `Content-Type: application/json`)
- **JSON request body**: textarea with a Format button for pretty-printing
- **Response details**: status code (color-coded by category), response time, response size
- **Dark/Light theme**: toggle persisted via `data-theme` attribute
- **Responsive layout**: works on desktop and mobile

## Usage

1. Open `index.html` in a modern browser.
2. Select an HTTP method.
3. Enter a URL.
4. Optionally add a JSON body and custom headers.
5. Click **Send**.
6. View the response — status, timing, size, and body.

> **Note**: Browser-based requests are subject to CORS policies. If an endpoint fails, check the browser console for CORS errors.

## Limitations

- CORS-restricted — cannot make requests to servers that don't permit cross-origin requests from the browser.
- No authentication helpers — credentials must be set manually via headers.
- Single static file — no persistence, history, or saved collections.

## License

MIT
