# Public deployment

## Requirements
- Linux VPS with Docker Engine and Docker Compose plugin.
- A domain with an A record pointing to the VPS IPv4 address.
- Inbound TCP ports 80 and 443 allowed in the VPS firewall.

## Configure and launch
1. Clone this repository on the VPS.
2. In `docker-compose.yml`, replace `NEXSEARCH_DOMAIN` value `localhost` with your domain.
3. Replace both example secrets with the same long random value. Do not commit real secrets.
4. Replace the sample SearXNG public URL with your actual search subdomain/domain.
5. Review SearXNG's public-instance guidance, bot detection, limiter and trusted-proxy settings before opening the service to the public. This starter compose keeps SearXNG private on the Docker network and intentionally does not publish its port.
6. Run `docker compose up -d --build`.
7. Check logs with `docker compose logs -f app searxng caddy`.
8. Verify `https://YOUR_DOMAIN/api/health` and test a search.

## Security before public launch
- Configure SearXNG abuse prevention and per-client rate limiting; a public unrestricted metasearch proxy can be abused.
- If enabling the SearXNG limiter, configure Valkey and narrowly scoped trusted proxy IPs. Do not blindly trust arbitrary X-Forwarded-For headers.
- Monitor resource usage, upstream search-engine blocks, abuse and logs.
- Keep SearXNG and its cache/limiter services private; never publish their ports directly.
- Add backups, updates and alerting.

This repository is deployment scaffolding, not a hosted service. A domain, VPS, DNS and production security configuration are required before NexSearch is publicly available.