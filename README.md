<h1 align="center"><img src="assets/logo/wordmark.svg" alt="tollgate" width="360"></h1>

A self-hosted hCaptcha solver that uses the vision model of your choice. It speaks the YesCaptcha API, so clients that support YesCaptcha only need a different base URL.

- **Your model.** Works with any OpenAI-compatible Chat Completions endpoint that accepts images.
- **Your IP.** Solves through the proxy you pass, so the token comes from the address that submits it.
- **Easy to debug.** Keeps the pictures and the model's answers of every solve.

> [!NOTE]
> Solving CAPTCHAs can break a site's terms of service. Use it for your own accounts and systems.

## Quick start

You need Docker and an API key for a vision model. Some hosted models decline CAPTCHAs, so pick one that accepts them.

Download the example settings:

```sh
curl -fsSL https://raw.githubusercontent.com/byzeni/tollgate/main/.env.example -o .env
```

Fill in `CLIENT_KEY` (any long random string, for example from `openssl rand -hex 16`) and the `MODEL_*` values, then start it:

```sh
docker run -d --name tollgate --restart unless-stopped \
  -p 127.0.0.1:8000:8000 --env-file .env -v tollgate-data:/data \
  ghcr.io/byzeni/tollgate:latest
```

The API is now at `http://127.0.0.1:8000`. Keep it private: anyone with the client key can spend your model budget.

## Usage

Create a task:

```sh
curl http://127.0.0.1:8000/createTask -H 'Content-Type: application/json' -d '{
  "clientKey": "your-client-key",
  "task": {
    "type": "HCaptchaTaskProxyless",
    "websiteURL": "https://www.example.com/",
    "websiteKey": "00000000-0000-0000-0000-000000000000"
  }
}'
# {"errorId":0,"taskId":"…"}
```

Then ask for the result every few seconds until `status` is `ready`:

```sh
curl http://127.0.0.1:8000/getTaskResult -H 'Content-Type: application/json' \
  -d '{ "clientKey": "your-client-key", "taskId": "…" }'
# {"errorId":0,"status":"processing"}
# {"errorId":0,"status":"ready","solution":{"gRecaptchaResponse":"…","token":"…","userAgent":"…"}}
```

Submit the token with the returned user agent. Results are kept for 10 minutes. Errors come back with `errorId: 1`, an `errorCode` and an `errorDescription`.

Optional task fields:

| Field | |
| --- | --- |
| `isInvisible` | `true` for an invisible widget. |
| `enterprisePayload.rqdata` | The site's `rqdata`, for hCaptcha Enterprise. |
| `proxyType`, `proxyAddress`, `proxyPort`, `proxyLogin`, `proxyPassword` | The proxy to solve through (`http` or `socks5`). Needs `"type": "HCaptchaTask"`. |

`POST /getBalance` checks a client key and `GET /health` tells whether the server is up.

## Configuration

Set these in `.env`. The first four are required.

| Variable | Default | |
| --- | --- | --- |
| `CLIENT_KEY` | | The key callers send as `clientKey`. |
| `MODEL_URL` | | Base URL of the model endpoint, including `/v1`. |
| `MODEL_NAME` | | A model that accepts images. |
| `MODEL_KEY` | | API key for the endpoint. Any value if it needs none. |
| `VISION_SYSTEM_PROMPT` | built in | Replaces the system prompt. Keep its [answer formats](src/vision.ts). |
| `LOCALE` | `en-US` | Browser language. Match it, and the time zone (`TZ`), to your proxy's country. |
| `BROWSER_OS` | `windows` | The OS the browser claims to be: `windows`, `macos` or `linux`. The Docker image only has the fonts for `windows`. |
| `BROWSER_IDLE` | `5 minutes` | Closes an unused browser after this time. |
| `HEADLESS` | `true` | `false` shows the browser window. Not in Docker. |
| `CONCURRENCY` | `2` | Solves at the same time. |
| `SOLVE_TIMEOUT` | `170 seconds` | Time limit per solve. |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn` or `error`. |
| `LOG_FORMAT` | `logfmt` | `logfmt`, `json` or `pretty`. |
| `HOST` | `127.0.0.1` | Listen address. `0.0.0.0` in Docker. |
| `PORT` | `8000` | Listen port. |
| `RUNS_DIR` | `runs` | Where the pictures and answers of each solve go. `/data/runs` in Docker. |

## Development

You need [Node.js](https://nodejs.org/) 24+ and [pnpm](https://pnpm.io/installation).

```sh
git clone https://github.com/byzeni/tollgate.git && cd tollgate
pnpm install
pnpm fetch-browser     # downloads the browser, once
cp .env.example .env   # then fill in the first four values
pnpm start
```

Run `pnpm check` (types, tests and build) before opening a pull request. Pull request titles follow [Conventional Commits](https://www.conventionalcommits.org/), which the release notes are made from.

## License

[MIT](LICENSE)
