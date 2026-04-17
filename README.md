# Smartlead Proxy

Cloudflare Worker that reverse-proxies `https://app.smartlead.ai` and strips iframe-blocking headers so it can be embedded in an `<iframe>`.

## What it does

- Proxies all requests (any method, path, query string, body) to `https://app.smartlead.ai`
- Strips `X-Frame-Options`, `Content-Security-Policy`, and `Content-Security-Policy-Report-Only` response headers
- Adds CORS headers to allow embedding from any origin
- Handles CORS preflight (`OPTIONS`) requests

## Prerequisites

- Node.js 18+
- Wrangler CLI: `npm install -g wrangler`
- A Cloudflare account

## Deployment

1. **Login to Cloudflare:**

   ```sh
   wrangler login
   ```

2. **Deploy the worker:**

   ```sh
   cd smartlead-proxy
   wrangler deploy
   ```

   Wrangler will output the worker URL, e.g. `https://smartlead-proxy.<your-subdomain>.workers.dev`

3. **Embed in an iframe:**

   ```html
   <iframe src="https://smartlead-proxy.<your-subdomain>.workers.dev" width="100%" height="800"></iframe>
   ```

## Local development

```sh
wrangler dev
```

Opens a local server at `http://localhost:8787` for testing.

## Custom domain (optional)

To use a custom domain instead of `*.workers.dev`, add a route in `wrangler.toml`:

```toml
routes = [
  { pattern = "proxy.yourdomain.com/*", zone_name = "yourdomain.com" }
]
```

Then run `wrangler deploy` again.
