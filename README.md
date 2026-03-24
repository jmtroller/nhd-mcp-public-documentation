# Nursing Home Database — MCP Registry publishing

This folder holds **`server.json`** for the official MCP Registry (`mcp-publisher`) and the **Ed25519 key** used for HTTP domain authentication.

## Public GitHub repo

The registry expects a **public** documentation repo (metadata only; the MCP runs on your servers):

**https://github.com/jmtroller/nhd-mcp-public-documentation**

Create that repo on GitHub (empty or with a README), then push **only** safe files from this folder:

| Include | Notes |
|--------|--------|
| `server.json` | Registry metadata (same as published) |
| `README.md` | Human-facing docs for integrators |
| `mcp-registry-auth` | Optional; public proof line (not secret) |

**Do not** commit `key.pem` (it is gitignored here).

After the repo exists, bump `version` in `server.json` and run `mcp-publisher publish` so the registry shows the real `repository.url`.

## Paths on this machine

| Item | Path |
|------|------|
| Registry metadata | `Laravel/public-repo-contents/server.json` |
| Private key (do not commit) | `Laravel/public-repo-contents/key.pem` |
| Proof line (same as public URL) | `Laravel/public-repo-contents/mcp-registry-auth` |
| Laravel serves proof from | `Laravel/mcp-registry-auth` (copy of the line above) |

## Why `mcp-publisher login` can fail with HTTP 401

The registry loads the public key from:

`https://nursinghomedatabase.com/.well-known/mcp-registry-auth`  
**(apex domain, no `www`)**

If nginx on the apex server only does `return 301 https://www...`, the registry sees **HTTP 301** and does **not** follow it — login fails with *"failed to fetch key"*.

### Fix (nginx): serve apex `/.well-known` with 200

In the **redirect** `server` block for `nursinghomedatabase.com` / `*.nursinghomedatabase.com`, add a `location` **before** the blanket redirect so the proof is fetched with a normal 200 body (proxy to www is fine):

```nginx
location = /.well-known/mcp-registry-auth {
    proxy_pass https://www.nursinghomedatabase.com/.well-known/mcp-registry-auth;
    proxy_ssl_server_name on;
    proxy_set_header Host www.nursinghomedatabase.com;
}

location / {
    return 301 https://www.nursinghomedatabase.com$request_uri;
}
```

Reload nginx, then verify:

```bash
curl -sI https://nursinghomedatabase.com/.well-known/mcp-registry-auth | head -1
# expect: HTTP/2 200
```

## Publish commands (run from this directory)

1. Set a real `repository.url` in `server.json` (public GitHub repo).
2. Ensure apex URL returns **200** (see above).
3. Login and publish:

```bash
cd /home/ubuntu/web/Laravel/public-repo-contents
PRIVATE_KEY="$(openssl pkey -in key.pem -noout -text | grep -A3 'priv:' | tail -n +2 | tr -d ' :\n')"
mcp-publisher login http --domain nursinghomedatabase.com --private-key "${PRIVATE_KEY}"
mcp-publisher validate
mcp-publisher publish --dry-run
mcp-publisher publish
```

Verify:

```bash
curl "https://registry.modelcontextprotocol.io/v0.1/servers?search=com.nursinghomedatabase/mcp"
```
