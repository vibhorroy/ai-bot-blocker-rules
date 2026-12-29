# AI Bot Blocker Rules (`robots.txt`, Apache `.htaccess`, Nginx, Caddy & Cloudflare WAF)

Production-ready, SEO-safe server rules and machine-readable JSON catalog (`bots.json`) to block CPU-draining AI scrapers (`Bytespider`, `CCBot`, `ClaudeBot`, `GPTBot`, `Amazonbot`, `Meta-ExternalAgent`, etc.) that cause **503 CPU limit** and **508 Resource Limit** errors on WordPress, WooCommerce, and web servers—**without blocking Googlebot, Bingbot, or AI Search citation bots**.

> **Interactive Generator (No Editing Needed):** Customize which bots to block and copy rules in 1 click at [bestwebhostguide.com/ai-bot-blocker](https://bestwebhostguide.com/ai-bot-blocker).
> **WordPress Admin?** Download the free GPLv2 WordPress plugin (`AI Bot Blocker Guard`) directly from [bestwebhostguide.com/ai-bot-blocker](https://bestwebhostguide.com/ai-bot-blocker).

---

## Why This Repo Exists

Aggressive AI crawlers frequently ignore `robots.txt` and hit uncached dynamic endpoints (WooCommerce filters, search queries, pagination, tag archives) hundreds of times per hour. Stopping them at the web server or WAF layer drops their requests **before PHP and MySQL ever spin up**.

## Included Ready-to-Use Files

| File | Target Platform | Best For |
|---|---|---|
| [`rules/robots.txt`](rules/robots.txt) | Any website root | Polite crawlers (`GPTBot`, `Google-Extended`, `Applebot-Extended`) |
| [`rules/apache.htaccess`](rules/apache.htaccess) | Apache / LiteSpeed / cPanel / Hostinger / SiteGround | Instant zero-PHP HTTP 403 blocking |
| [`rules/nginx-block-ai-bots.conf`](rules/nginx-block-ai-bots.conf) | Nginx / Cloudways / VPS / RunCloud | Include inside `server { ... }` block |
| [`rules/cloudflare-waf-expression.txt`](rules/cloudflare-waf-expression.txt) | Cloudflare Free/Pro WAF Custom Rules | Edge blocking before traffic reaches your origin |
| [`rules/caddy-block-ai-bots.Caddyfile`](rules/caddy-block-ai-bots.Caddyfile) | Caddy v2 | Clean matcher snippet for Caddyfile |
| [`bots.json`](bots.json) | Automation / Terraform / Ansible / CI | Machine-readable list of 23 crawlers grouped by category |

---

## Crawler Classification (`bots.json`)

### Blocked in Default Rules (High-CPU Scrapers & AI Training)
- **Scrapers:** `Bytespider`, `CCBot`, `Amazonbot`, `Meta-ExternalAgent`, `PetalBot`, `Diffbot`, `ImagesiftBot`
- **AI Model Training:** `GPTBot`, `ClaudeBot`, `anthropic-ai`, `Google-Extended`, `Applebot-Extended`, `cohere-ai`, `FacebookBot`

### Kept Allowed by Default (SEO & AI Search Citations)
- **Search Engines (Never Blocked):** `Googlebot`, `Bingbot`, `DuckDuckBot`, `Applebot`
- **AI Search / Live User Browsing:** `OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `Perplexity-User`, `Claude-SearchBot`

---

## Quick Verification After Deploying

Test that a blocked scraper receives `HTTP 403` while normal search engines still receive `HTTP 200`:

```bash
# Should return HTTP/2 403
curl -I -A "Bytespider" https://yourdomain.com/

# Should return HTTP/2 200
curl -I -A "Googlebot" https://yourdomain.com/
```

Want to verify your live TTFB improvement, HTTP/3 support, and origin caching headers? Run a free probe with [BestWebHostGuide Host & TTFB Checker](https://bestwebhostguide.com/host-checker).

---

## Contributing & License

Spotted a new aggressive AI scraper User-Agent? Open a PR updating `bots.json` and the `rules/` snippets.
Released under the [MIT License](LICENSE).
