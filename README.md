# ☁️ Cloudflare in 2026 — What Services There Are and What to Pick

**Cloudflare** sits in front of websites (DNS, CDN, SSL, DDoS protection, firewall) and also runs code and stores
data at the edge (Workers, R2, D1…), connects private servers without open ports (Tunnel) and protects teams
(Zero Trust). Most of the basics are **free**.

This guide is a map: every service family in one place, what it is for, and the price.

*Checked on cloudflare.com and developers.cloudflare.com in December 2026. Prices change — confirm at
[cloudflare.com/plans](https://www.cloudflare.com/plans/).*

Step-by-step guides:
* 🌐 [gde-cloudflare-dns-ssl](https://github.com/zimindev/gde-cloudflare-dns-ssl) — put a website behind Cloudflare: DNS, SSL, redirects, cache
* ⚡ [gde-cloudflare-workers](https://github.com/zimindev/gde-cloudflare-workers) — static sites and code on Workers
* 🚀 [gde-cloudflare-github-pages](https://github.com/zimindev/gde-cloudflare-github-pages) — deploy from GitHub (Workers / Pages / GitHub Pages)
* 🪣 [gde-cloudflare-r2](https://github.com/zimindev/gde-cloudflare-r2) — S3-compatible storage without egress fees
* 🚇 [gde-cloudflare-tunnel](https://github.com/zimindev/gde-cloudflare-tunnel) — publish a home/office server without opening ports + Access login
* 🧰 [cli-cloudflare-wrangler](https://github.com/zimindev/cli-cloudflare-wrangler) — Wrangler CLI
* 🛡️ [cli-warp-cloudflare](https://github.com/zimindev/cli-warp-cloudflare) — WARP client on Linux

---

## 🗺️ Quick map: what do I need?

| I want to… | Take | Price |
| --- | --- | --- |
| Speed up and protect my website, free HTTPS | **DNS + CDN + Universal SSL** (Free plan) | **$0** |
| Redirect `www` → root, HTTP → HTTPS | **Redirect Rules** | $0 |
| Host a static site / SPA | **Workers static assets** (or Pages) | **$0** |
| Small API / backend / cron jobs | **Workers** | $0 → $5 / mo |
| Database for a Worker | **D1** (SQLite), **KV**, **Durable Objects** | free tier |
| Store files, backups, media | **R2** | 10 GB free, egress free |
| Open a home server / NAS / admin panel to the internet safely | **Tunnel** + **Access** | $0 (up to 50 users) |
| Forward mail `info@mydomain` to Gmail | **Email Routing** | $0 |
| Captcha without puzzles | **Turnstile** | free tier |
| Buy a domain at cost | **Registrar** | registry price, no markup |
| Faster / private DNS & VPN-like on my PC | **1.1.1.1 + WARP** | $0 |

---

## 💳 Website plans (Application Services)

| | **Free** | **Pro** | **Business** | **Enterprise** |
| --- | --- | --- | --- | --- |
| Price | $0 | $20 / mo yearly, $25 monthly | $200 / mo yearly, $250 monthly | contract |
| DNS, CDN, Universal SSL, unmetered DDoS | ✅ | ✅ | ✅ | ✅ |
| WAF + Free Managed Ruleset | ✅ | ✅ | ✅ | ✅ |
| Lossless image optimization | — | ✅ | ✅ | ✅ |
| APO (WordPress page cache at the edge) | $5 / mo add-on | ✅ | ✅ | ✅ |
| Rules (Cache, Redirect, Config, Origin…) + Bulk Redirects | 70 + 10K | 225 + 25K | 450 + 50K | 2,700 + 1M |
| Partial (CNAME) DNS setup | — | — | ✅ | ✅ |
| 100% uptime SLA, PCI DSS 4.0 | — | — | ✅ | ✅ |
| Support | community, docs | tickets | tickets + chat | 24/7 phone |

👉 For most small business sites, blogs and shops **Free is enough**. Pro is worth it for image optimization,
APO for WordPress and more WAF rules.

---

## 🌐 Network & website services

| Service | What | Price |
| --- | --- | --- |
| **DNS** | Fast authoritative DNS, DNSSEC | free |
| **CDN** | Caches your site in 300+ cities | free |
| **SSL / TLS** | Universal SSL certificate, Origin CA certificates for your server | free; Advanced Certificate Manager paid |
| **DDoS Protection** | Unmetered, always on | free |
| **WAF** | Firewall rules, managed rulesets, rate limiting | basic free, more on Pro+ |
| **Rules** | Redirect, Cache, Configuration, Origin, Transform rules (Page Rules are legacy) | included per plan |
| **Turnstile** | Privacy-friendly CAPTCHA replacement | free tier |
| **Web Analytics** | Cookie-free visitor stats | free |
| **Email Routing** | Custom-domain addresses forwarded to your inbox | free |
| **Load Balancing**, **Argo Smart Routing**, **Waiting Room**, **Spectrum**, **China Network** | Advanced traffic management | paid |
| **Registrar** | Domains at registry cost, 430+ TLDs, free WHOIS privacy & DNSSEC | from ~$7.85 / year |

---

## ⚡ Developer Platform

Code and data that run in Cloudflare's network — no servers.

| Product | What | Free | Paid ($5 / mo account minimum) |
| --- | --- | --- | --- |
| **Workers** | JavaScript / TypeScript / Python / WASM functions | 100,000 requests / day, 10 ms CPU | 10M requests + 30M CPU-ms / mo, then $0.30 / M requests, $0.02 / M CPU-ms |
| **Static assets** (Workers) | Host static sites / SPAs | **unlimited free** asset requests | same |
| **Pages** | Older static-site product (still works; new projects → Workers) | 500 builds / mo, 20,000 files | — |
| **KV** | Key-value store | 100k reads, 1k writes / day, 1 GB | 10M reads, 1M writes / mo |
| **D1** | Serverless SQLite database | 5M rows read, 100k written / day, 5 GB | 25B reads, 50M writes / mo |
| **Durable Objects** | Stateful objects, WebSockets, coordination | 100k requests / day (SQLite) | 1M requests / mo |
| **Queues** | Message queues | 10,000 ops / day | 1M ops / mo |
| **R2** | S3-compatible object storage, **no egress fees** | 10 GB, 1M Class A, 10M Class B / mo | $0.015 / GB-month |
| **Hyperdrive** | Speeds up your existing Postgres / MySQL | 100,000 queries / day | unlimited |
| **Workflows**, **Containers**, **Sandboxes**, **Browser Run** | Long jobs, containers, headless browser | — | usage-based |
| **Email Service** | Receive (Routing) and send (beta) email from Workers | routing free | sending to any address on Paid |
| **Images**, **Stream**, **RealtimeKit** | Image resizing, video hosting, live audio/video | — | usage-based |

## 🤖 AI

| Product | What |
| --- | --- |
| **Workers AI** | Run open models (LLMs, images, speech) via API, pay per use |
| **AI Gateway** | Proxy for OpenAI / Anthropic / etc.: caching, rate limits, logs, cost tracking |
| **Vectorize** | Vector database for RAG |
| **AI Search** | Managed search / RAG over your content |
| **Agents** | SDK and runtime for AI agents on Workers + Durable Objects |

---

## 🔐 Zero Trust / SASE (Cloudflare One)

Secure access for teams instead of a classic VPN.

| Plan | Price | Users |
| --- | --- | --- |
| **Free** | $0 forever | up to **50** |
| **Pay-as-you-go** | $7 / user / month | unlimited |
| **Contract** | custom | — |

Included on all plans: **Access** (login in front of apps — ZTNA), **Gateway** (secure web gateway, DNS filtering),
**Tunnel** (app connector), **Cloudflare One Client** (formerly WARP for teams), digital experience monitoring.
Extras: Browser Isolation, CASB, DLP, Email Security.

---

## 🖥️ For your own devices

* **1.1.1.1** — fast, private public DNS (`1.1.1.1`, `1.0.0.1`; families: `1.1.1.2` malware, `1.1.1.3` malware + adult).
* **1.1.1.1 with WARP** — free encrypted connection for phones and PCs (WARP+ paid). Linux: [cli-warp-cloudflare](https://github.com/zimindev/cli-warp-cloudflare).

---

## 💡 Good to know

* **One account, many sites:** each domain is a *zone*; Free plan per zone.
* **Nameservers:** you get two Cloudflare nameservers (e.g. `lily.ns.cloudflare.com`) and set them at your registrar.
* **Orange cloud = proxied** (CDN, SSL, protection). **Grey cloud = DNS only.** Mail (MX) is always DNS only.
* **SSL mode** must be **Full (strict)** if your server has a valid certificate — "Flexible" often causes redirect loops.
* **Page Rules are legacy** — use Redirect / Cache / Configuration Rules for new setups.
* **Pages → Workers:** Cloudflare recommends Workers (static assets) for new sites; Pages keeps working.
* **No egress fees** on R2 and Workers — a big difference to AWS / GCP.

---

## 📚 Links

* Plans: [cloudflare.com/plans](https://www.cloudflare.com/plans/)
* Products: [cloudflare.com/products](https://www.cloudflare.com/products/)
* Docs: [developers.cloudflare.com](https://developers.cloudflare.com/)
* Workers pricing: [developers.cloudflare.com/workers/platform/pricing](https://developers.cloudflare.com/workers/platform/pricing/)
* R2 pricing: [developers.cloudflare.com/r2/pricing](https://developers.cloudflare.com/r2/pricing/)
* Status: [cloudflarestatus.com](https://www.cloudflarestatus.com/)
