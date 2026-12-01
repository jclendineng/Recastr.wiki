Recastr can route yt-dlp traffic through a proxy. Configure it under **Settings → Connection → Proxy**, which has three modes:

- **No proxy** - direct connections (default).
- **Manual proxy URL** - one fixed proxy passed to yt-dlp as `--proxy`. Supports `http`, `https`, `socks4`, and `socks5` (eg: `http://user:pass@host:8080`). The **Test** button checks it with a lightweight IP-echo request and reports the exit IP.
- **Proxy list file (`proxy.json`)** - a list of proxies; **one is picked at random for each yt-dlp request**. Manage it in the **Proxy File** box (upload / download / clear / test). It's stored at `/config/extras/proxy.json`.

## `proxy.json` format

Only `host`, `port`, `protocol`, `username`, and `password` are used; anything else is ignored. Each entry needs at least a host and port, and `protocol` defaults to `http`:

```json
[
  {
    "host": "203.0.113.10",
    "port": 8080,
    "protocol": "http",
    "username": "",
    "password": ""
  }
]
```

## What gets proxied

- **Always (when a proxy is set):** every yt-dlp call - indexing, metadata, availability checks, thumbnails, downloads - plus yt-dlp's self-update.
- **Opt-in (`Also use proxy for RSS & YouTube API requests`):** Recastr's own RSS-feed and YouTube Data API requests. These can only go through a plain `http` proxy; with an `https` or SOCKS proxy they fall back to a direct connection (yt-dlp still uses the proxy). Leave this off to keep your API-key traffic off third-party proxies.

Changes take effect on the next request, with no restart. A failing proxy shows up as a normal yt-dlp error; in list-file mode the next retry picks a fresh random proxy. There's no health-checking or automatic rotation on failure.
