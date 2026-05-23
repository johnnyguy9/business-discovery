# business-discovery

Data discovery tool for local-business lead generation. A Vite + TypeScript
frontend talks to a Node backend that scrapes and enriches public business
information.

> **Status:** internal tool. Not intended for general distribution.

## What's here

| Path | What it is |
| --- | --- |
| `index.html`, `src/`, `public/` | Vite frontend |
| `backend/` | Node service that handles scraping and API calls |
| `vite.config.ts`, `tsconfig*.json` | Build config |
| `vercel.json` | Vercel deployment manifest |
| `.env.example` | Required environment variables (copy to `.env`) |
| `VERCEL_SETUP.md` | Deployment notes |
| `TROUBLESHOOTING.md` | Known issues and fixes |

## Quickstart

```bash
# 1. Install
npm ci

# 2. Configure environment
cp .env.example .env
# Edit .env with your real keys — do NOT commit it.

# 3. Run the frontend
npm run dev

# 4. Run the backend (separate shell)
cd backend && npm ci && npm run dev
```

The frontend defaults to `http://localhost:5173`. The backend port is set in
`backend/.env` or via `PORT`.

## Deploying

Deploy to Vercel via the dashboard or `vercel --prod`. See
[`VERCEL_SETUP.md`](./VERCEL_SETUP.md) for the full project configuration.

## Troubleshooting

See [`TROUBLESHOOTING.md`](./TROUBLESHOOTING.md). Common issues: missing env
vars, CORS, rate limits from upstream data providers.

## Contributing

See [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## License

MIT. See [`LICENSE`](./LICENSE).
