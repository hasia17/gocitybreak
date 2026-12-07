# Deploy to a single Mikrus VPS behind Cloudflare with Docker Compose and GitHub Actions

The whole application (Postgres, the Go backend, the worker and the Angular frontend) runs on a single VPS from Mikrus under Docker Compose. Every push to `main` triggers a GitHub Actions pipeline that tests, builds the images, publishes them to GitHub Container Registry and swaps the version on the server; the server only pulls images and never builds them. We chose a VPS over managed services (e.g. Fly.io, Netlify) because it is cheaper, keeps everything in one place, runs locally exactly as in production, and requests to Ryanair's unofficial API from a small VPS's address are less likely to be blocked than from big cloud providers' addresses (see ADR-0002).

A Mikrus server has no IPv4 address of its own and no ports 80 or 443: about 300 servers share one IPv4 with a few forwarded ports, and each server has its own IPv6. So `gocitybreak.pl` uses Cloudflare's DNS and proxy: Cloudflare answers visitors over IPv4 and IPv6, terminates HTTPS, and reaches the server over its IPv6. There is no reverse proxy with automatic HTTPS (Caddy) on the server; the frontend container listens on port 80 of the server's IPv6. The setup was checked during a 30-day Mikrus trial (#14, 2026-11-11), and Ryanair's fare endpoints answered the server over both IPv6 and the shared IPv4.

## Considered Options

- **Hetzner Cloud with Caddy and automatic HTTPS**: the best price for its performance and a dedicated IPv4, so the domain could point straight at the server. A new account has to send an ID or prepay about 25 €. Kept as the fallback.
- **AWS, DigitalOcean or Vultr**: big-cloud address ranges are the most likely to be blocked by Ryanair, and AWS gives less RAM for the money.
- **Managed services (Fly.io, Netlify)**: less to run ourselves, but more expensive, the stack is split across services, and production stops matching the local Compose setup.

## Consequences

Cloudflare runs in SSL mode "Flexible": visitors talk HTTPS to Cloudflare, and Cloudflare talks plain HTTP to the server. The traffic between Cloudflare and the server is unencrypted, and the server's IPv6 port 80 and the forwarded IPv4 port `20369` both serve the app directly, without Cloudflare. That's acceptable while the app has no accounts or personal data; anything that adds them should first move to an encrypted origin (e.g. Cloudflare's "Full (strict)" mode with an origin certificate).

Mikrus bills only yearly and doesn't guarantee CPU, so sustained load may be throttled; the worker is rate-limited, so it shouldn't get there. Moving to a provider with a dedicated IPv4 means either keeping Cloudflare in front or bringing back a reverse proxy that obtains its own certificate.

How deploys work, the server layout and rollback are described in `docs/deploy.md`.
