# NexSearch

Thai-first multi-category search interface powered by a self-hosted SearXNG instance.

## Features
- Search web, images, videos, news, academic/science, technology and files.
- SearXNG JSON API is called by the backend; provider is not called directly from the browser.
- Browser-local search history and responsive dark interface.
- Express API rate limiting and health endpoint.

## Local development
Requires Node.js 20+.

```bash
npm install
cp .env.example .env
npm run dev
```

Run SearXNG separately and set `SEARXNG_BASE_URL=http://localhost:8080`. Enable JSON output in SearXNG `settings.yml`.

## Public deployment
See [DEPLOY_PUBLIC.md](./DEPLOY_PUBLIC.md). Configure a domain and VPS before deploying. Review SearXNG abuse prevention, rate limits, trusted proxies and provider policies before exposing a public search service.

## API
- `GET /api/health`
- `GET /api/search?q=term&category=general&page=1`

## License
MIT