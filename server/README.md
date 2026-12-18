# Hookd

Hookd is a lightweight, memory-efficient interaction server designed to capture DNS, HTTP and SMTP callbacks.

## Features

- 🚀 **High Performance** - Handles dozens of requests per second
- 💾 **Memory Efficient** - With configurable eviction
- 📊 **Observable** - Built-in metrics and structured logging
- 🎯 **Simple** - Single binary, YAML configuration, no dependencies
- 📬 **Disposable mailboxes** - Optional inbound SMTP capture, reception only

## Quick Start

### Installation

**Available binaries:**
- `hookd-linux-amd64` - Linux x86_64
- `hookd-linux-arm64` - Linux ARM64
- `hookd-darwin-amd64` - macOS Intel
- `hookd-darwin-arm64` - macOS Apple Silicon

Download from [latest build artifacts](https://github.com/JoshuaMart/Hookd/actions/workflows/build.yml).

```bash
chmod +x hookd-linux-amd64
sudo mv hookd-linux-amd64 /usr/local/bin/hookd

# Create config directory
sudo mkdir -p /etc/hookd
sudo cp config.example.yaml /etc/hookd/config.yaml

# Create certs directory (for Let's Encrypt)
sudo mkdir -p /var/lib/hookd/certs
```

### Configuration

Edit `/etc/hookd/config.yaml`:

```yaml
server:
  domain: "hookd.domain.tld"  # Your domain
  public_ips: []              # IPv4s in DNS A answers; auto-detected if empty (set behind NAT)
  dns:
    enabled: true
    port: 53                  # UDP and TCP
    bind_address: ""          # bind a single IP to coexist with a stub resolver
    nameservers: []           # delegated NS names and their glue IPs; empty = the apex
    soa_minimum_ttl: "60s"    # negative-caching TTL (SOA MINIMUM)
    max_tcp_connections: 256  # beyond it, new TCP connections are closed
    rate_limit:               # UDP replies per source /24 (IPv4) or /56 (IPv6)
      enabled: true
      responses_per_second: 100
      burst: 500
  http:
    port: 80
  https:
    enabled: true
    port: 443
    autocert: true
    cache_dir: "/var/lib/hookd/certs"
  smtp:
    enabled: false              # Opt-in: binds port 25 and receives public mail
    port: 25
    bind_address: ""            # Empty binds all interfaces
    max_message_bytes: 262144   # Advertised via SIZE; above it, 552
    max_recipients: 10          # Past it, 452
    max_concurrent: 50          # Past it, 421
    read_timeout: "60s"         # One command or data line
    session_timeout: "5m"       # A whole session
  api:
    auth_token: "" # If empty, a random token will be generated at startup
    listener:
      enabled: false            # true serves the API on its own (private) port only
      bind_address: ""          # e.g. the private IP; empty binds all interfaces
      port: 8443
      tls: "acme"               # acme, file (cert_file/key_file) or none
    owner_secret:
      enabled: false            # true: each hook is readable only with its owner secret
      max_long_lived_hooks: 0   # per-owner share of long_lived.max_hooks; 0 = no per-owner cap

eviction:
  interaction_ttl: "1h"      # TTL for interactions
  hook_ttl: "24h"            # TTL for hooks (ephemeral threshold)
  max_per_hook: 1000         # Max interactions per hook
  max_memory_mb: 1800        # Memory limit
  max_hook_memory_mb: 0      # Captured data one in-memory hook may hold; 0 = auto

long_lived:
  enabled: true                       # Persist long-lived hooks to SQLite
  max_ttl: "720h"                     # Absolute cap on a long-lived ttl
  max_hooks: 500                      # Max long-lived hooks (429 past this)
  max_interaction_body_bytes: 65536   # Persisted body truncation
  max_metadata_bytes: 8192            # Max per-hook metadata size
  db_path: "/var/lib/hookd/longlived.db"

storage:
  backend: "local"                    # local, or redis to run several instances
  redis:
    addr: "localhost:6379"            # Redis 7.0+ or Valkey 7.2+, no cluster mode
    key_prefix: "hookd:"

observability:
  metrics_enabled: true
  metrics_require_auth: false # true requires the API key for /metrics
  log_level: "info"
  log_format: "json"
```

### Ephemeral vs long-lived hooks

By default hooks are **ephemeral**: kept in memory and evicted after
`eviction.hook_ttl`. A registration whose `ttl` exceeds `hook_ttl` is a
**long-lived** hook, persisted to the SQLite database at `long_lived.db_path` so
it survives restarts — the right model for stored-XSS detection, where a payload
may fire days after injection and an in-memory-only server would drop the
interaction silently after a restart. Long-lived hooks are bounded by
`long_lived.max_ttl` and `long_lived.max_hooks`; discover which ones have fired
with `GET /activity`, then read them with `GET /poll/:id` — preferably with a
cursor (see [Cursor reads](#cursor-reads-and-acknowledgement)), so nothing is
deleted before you have stored it.

### Private API listener (optional)

By default the API answers on the public HTTP/HTTPS ports, on the apex domain or
the server IP, protected by `X-API-Key` alone. With
`server.api.listener.enabled`, it moves to a port of its own, meant to be
reachable from a private network only (internal load balancer, VPC, mesh):

- The public listeners keep capture and `/health`, `/healthz` only. A request
  to `/register`, `/poll`, `/read`, `/ack`, `/activity`, `/hooks` or `/metrics`
  there falls through to capture and gets the same empty `200` as any unknown
  path — no `401`, nothing that reveals an API.
- The private listener serves the API (same `X-API-Key` check), `/metrics`
  (when `metrics_enabled`; `metrics_require_auth` still applies), `/health`
  and `/healthz`. It never captures: any other path, whatever the `Host`, is a
  `404`.

A leaked key is then useless from the internet, and `/activity` and `/metrics`
are no longer exposed there. Three TLS modes:

| `tls` | Certificate | Requirements |
|-------|-------------|--------------|
| `acme` (default) | The wildcard certificate managed for `server.domain`, obtained once and shared with the HTTPS listener | `https.enabled` and `https.autocert`; clients connect with SNI/`Host` = `server.domain` (another SNI fails the handshake, logged as a warning) |
| `file` | `cert_file` and `key_file`, e.g. from an internal CA or cert-manager | Both files; a rotated pair is picked up within a minute, no restart (a half-written one is retried) |
| `none` | None: plain HTTP | Only behind a TLS-terminating proxy or mesh; the API's HTTPS requirement is not enforced and a warning is logged |

With `acme` or `file` the port speaks HTTPS only: point load balancer health
checks at `/healthz` over HTTPS, or use a TCP check. The port must differ from
the HTTP, HTTPS, SMTP and DNS ports. Every key can
be set from the environment, e.g. `HOOKD_SERVER_API_LISTENER_ENABLED=true`,
`HOOKD_SERVER_API_LISTENER_PORT=8443`, `HOOKD_SERVER_API_LISTENER_TLS=file`.
Clients need no change: point their base URL at the private listener, e.g.
`https://hookd.domain.tld:8443`.

### Owner secrets (optional)

Every client holding the API token can read, and drain, any hook whose ID it
learns, and hook IDs are not secret: they travel in DNS names and payloads.
With `server.api.owner_secret.enabled` (`HOOKD_SERVER_API_OWNER_SECRET_ENABLED`),
each hook belongs to the secret sent in the `X-Hookd-Secret` header at
registration, and only requests carrying that secret can poll, read,
acknowledge or list it. The API token is still required.

- `POST /register` accepts a secret of 32 to 256 visible ASCII characters (`400`
  otherwise); pick a random value of at least 128 bits. Without one, the server
  generates a 256-bit secret and returns it once, in a top-level `secret`
  field. The same secret on several registrations groups their hooks under one
  owner.
- `GET`/`DELETE /poll/:id`, `POST /poll`, `/read`, `/ack`, `GET /hooks` and
  `/activity` answer `401` without the header, before looking at the body. A
  hook of another owner gets the same response as an unknown one; `/hooks` and
  `/activity` list only the requester's hooks, the metadata filter applying
  within them.
- `long_lived.max_hooks` is shared by every owner. Set
  `server.api.owner_secret.max_long_lived_hooks` to cap each owner's share
  (`429` "long-lived hook limit reached for this owner" past it), so one client
  cannot exhaust it for the others. Hooks without an owner are not counted.
- A secret sent over plaintext to a server that enforces HTTPS is refused and
  logged as a warning: it cannot be revoked, so register new hooks under a new
  secret.
- Only `SHA-256(secret)` is stored (a hook field in memory, an indexed `owner`
  column in SQLite, an `owner` field plus an `o:<hash>` index in Redis). Logs show
  its first 8 hex characters at most.
- Hooks that exist when the option is turned on have no owner: they keep
  capturing until they expire, but no request can reach them through the API.
  Turning the option off again makes every hook readable with the token alone.

### Running several instances

With `storage.backend: redis`, every hook and interaction is kept in a shared
Redis or Valkey server instead of the process, so you can put several instances
behind a load balancer: a hook registered on one instance captures on any of
them, and a poll on any instance returns it exactly once. Long-lived hooks,
ACME challenge records and certificates are stored in Redis too, so
`long_lived.db_path` and `server.https.cache_dir` are unused: any instance
answers Let's Encrypt's DNS-01 query, and a lock in Redis lets a single instance
obtain or renew the wildcard certificate for all of them. Eviction runs on one
instance at a time, under a lease kept in Redis.

- Use Redis 7.0+ or Valkey 7.2+ (for example ElastiCache or MemoryDB) without
  cluster mode, and set `maxmemory-policy noeviction`.
- Use a network load balancer that preserves the client IP (UDP/TCP 53, TCP 25
  and 80), since the source IP is part of every interaction.
- With the [private API listener](#private-api-listener-optional), each
  instance exposes its API port behind an internal load balancer only, and
  clients use that load balancer's address; the public one carries capture.
- The TLS private key is stored in Redis: enable TLS in transit, encryption at
  rest and authentication on the server.
- Put Redis next to the instances (same region, private network): every capture
  writes to it. Hook lookups are cached (`storage.redis.has_cache_size`), and
  DNS captures are written in the background so answers never wait on Redis;
  past 10,000 pending writes, DNS captures are dropped with a warning.

### Mail capture (optional)

With `server.smtp.enabled`, a registered hook also answers at
`<hookid>@hookd.domain.tld`, and at `<hookid>+anylabel@hookd.domain.tld` for
free — sub-addressing needs no extra API call, and the label is stored on the
interaction so you can see which site leaked the address. Mail arrives as an
ordinary interaction of type `smtp`, read back with `GET /poll/:id`.

Reception only: Hookd never sends, relays or bounces. A recipient outside the
domain gets `550 5.7.1`; every address under it gets a uniform `250` whether or
not a hook exists, so the server is neither an open relay nor an enumeration
oracle for live hook IDs. There is no SPF/DKIM/DMARC verification — the raw
message is the signal.

Deploying it needs nothing in DNS (the server already answers MX for every name
under the domain, pointing at itself), but port 25 is privileged — grant
`CAP_NET_BIND_SERVICE` as for port 53 — and some hosting providers filter
inbound 25.

### DNS Setup

Configure your DNS records:

```
hookd.domain.tld.        A       YOUR_SERVER_IP
hookd.domain.tld.        NS      hookd.domain.tld.
```

Hookd answers DNS on UDP and TCP (truncated UDP answers set TC so resolvers
retry over TCP; open TCP connections are capped by
`server.dns.max_tcp_connections`), and returns an SOA at the apex and in the
authority section of empty answers, except for ACME challenge names, so a
challenge is never cached as missing.

UDP replies are rate limited per source prefix (`server.dns.rate_limit`), so
Hookd cannot be used to reflect traffic at a spoofed victim. A query over the
limit is still recorded as an interaction; its reply is an empty truncated one,
no larger than the query, so a real resolver retries over TCP, which is not
limited and which a spoofed source cannot complete. Keep TCP/53 reachable and,
behind a load balancer, preserve the client source IP: otherwise every query
shares one bucket and falls back to TCP.

#### Several addresses (load balancer, one IP per zone)

To survive the loss of one address, delegate to two name servers, each with a
glue record pointing at a different public IP, and list every IP in
`server.public_ips`. For a load balancer with one static IP per availability
zone:

```
; in the parent zone (domain.tld)
hookd.domain.tld.        NS      ns1.hookd.domain.tld.
hookd.domain.tld.        NS      ns2.hookd.domain.tld.
ns1.hookd.domain.tld.    A       203.0.113.7
ns2.hookd.domain.tld.    A       198.51.100.9
```

```yaml
server:
  public_ips: ["203.0.113.7", "198.51.100.9"]
  dns:
    nameservers:
      - name: "ns1.hookd.domain.tld"
        ip: "203.0.113.7"
      - name: "ns2.hookd.domain.tld"
        ip: "198.51.100.9"
```

A answers for hook names then carry both IPs, so HTTP(S) and SMTP callbacks
fall back to the other one; NS at the apex returns `ns1`/`ns2` with their glue,
and `ns1`/`ns2` resolve to their own IP only, matching the parent zone. Name
server labels are never issued as hook IDs. The load balancer must forward port
53 on both UDP and TCP (e.g. an NLB `TCP_UDP` listener).

### Running

```bash
# Start the server
sudo hookd --config /etc/hookd/config.yaml

# Output:
# {"level":"info","time":"2025-10-01T10:00:00Z","msg":"auth token generated","token":"a1b2c3d4e5f6g7h8"}
# {"level":"info","time":"2025-10-01T10:00:00Z","msg":"hookd starting","version":"0.1.0","domain":"hookd.domain.tld"}
# {"level":"info","time":"2025-10-01T10:00:00Z","msg":"dns server starting","port":53}
# {"level":"info","time":"2025-10-01T10:00:00Z","msg":"http server starting","port":80}
# {"level":"info","time":"2025-10-01T10:00:00Z","msg":"https server starting (autocert)","port":443}
```

### Systemd Service

Create `/etc/systemd/system/hookd.service`:

```ini
[Unit]
Description=Hookd Interaction Server
After=network.target

[Service]
Type=simple
User=root
ExecStart=/usr/local/bin/hookd --config /etc/hookd/config.yaml
Restart=on-failure
RestartSec=5s
LimitNOFILE=65536
MemoryMax=2G

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl daemon-reload
sudo systemctl enable hookd
sudo systemctl start hookd
sudo systemctl status hookd
```

### Docker

Images are published to `ghcr.io/joshuamart/hookd` for `linux/amd64` and
`linux/arm64`:

| Tag | Built from |
|---|---|
| `latest`, `X.Y.Z`, `X.Y`, `X` | a `server/vX.Y.Z` release tag |
| `edge` | the `main` branch |
| `sha-<commit>` | any push to `main` or a release tag |

```bash
docker run -d --name hookd --network host --restart unless-stopped \
  -v hookd-data:/var/lib/hookd \
  -e HOOKD_SERVER_DOMAIN=hookd.domain.tld \
  -e HOOKD_SERVER_API_AUTH_TOKEN=change-me \
  ghcr.io/joshuamart/hookd:latest
```

- The image ships `config.example.yaml` as `/etc/hookd/config.yaml`; every key
  can be overridden with a `HOOKD_*` variable, or mount your own file:
  `-v ./config.yaml:/etc/hookd/config.yaml:ro`.
- `/var/lib/hookd` holds the Let's Encrypt certificates and the long-lived
  SQLite database: keep it on a volume so they survive container upgrades.
- The server runs as a non-root user (`nonroot`, UID 65532) with only
  `CAP_NET_BIND_SERVICE`, enough for ports 53, 80, 443 and 25.
- `--network host` is recommended: DNS sees the real source address (needed by
  the response rate limiter) and public IP auto-detection works. With port
  mapping instead (`-p 53:53/udp -p 53:53/tcp -p 80:80 -p 443:443`), set
  `HOOKD_SERVER_PUBLIC_IPS`, since auto-detection would return the container's
  address.
- The image has no shell; check health from outside with `GET /healthz`.

To build it yourself: `docker build -t hookd --build-arg VERSION=dev server/`.

## Usage

### API Endpoints

The examples use the apex domain on the public ports. With the
[private API listener](#private-api-listener-optional) enabled, send them to
that listener instead.

#### POST /register

Create one or more hooks.

**Request (single hook):**
```bash
curl -X POST https://hookd.domain.tld/register \
  -H "X-API-Key: YOUR_TOKEN"
```

**Response (single hook):**
```json
{
  "id": "abc123",
  "dns": "abc123.hookd.domain.tld",
  "http": "http://abc123.hookd.domain.tld",
  "https": "https://abc123.hookd.domain.tld",
  "smtp": "abc123@hookd.domain.tld",
  "created_at": "2025-10-01T10:30:00Z"
}
```

`smtp` is present only when `server.smtp.enabled` is set: a deployment with no
mail listener does not advertise an address that would black-hole.

**Request (multiple hooks):**
```bash
curl -X POST https://hookd.domain.tld/register \
  -H "X-API-Key: YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"count": 2}'
```

**Response (multiple hooks):**
```json
{
  "hooks": [
    {
      "id": "abc123",
      "dns": "abc123.hookd.domain.tld",
      "http": "http://abc123.hookd.domain.tld",
      "https": "https://abc123.hookd.domain.tld",
      "created_at": "2025-10-01T10:30:00Z"
    },
    {
      "id": "def456",
      "dns": "def456.hookd.domain.tld",
      "http": "http://def456.hookd.domain.tld",
      "https": "https://def456.hookd.domain.tld",
      "created_at": "2025-10-01T10:30:01Z"
    }
  ]
}
```

**Parameters:**
- `count` (optional): Number of hooks to create (default: 1)
- `ttl` (optional): Lifetime as a Go duration (`168h`) or day count (`7d`). A
  value above `eviction.hook_ttl` registers a durable **long-lived** hook
  (persisted, survives restarts), capped at `long_lived.max_ttl`. Omit for an
  ephemeral hook.
- `metadata` (optional): Arbitrary JSON object stored with the hook and echoed
  back on poll. Capped at `long_lived.max_metadata_bytes`.

Long-lived responses include a non-zero `expires_at` and echo `metadata`.
Registering past `long_lived.max_hooks` returns HTTP 429.

With [owner secrets](#owner-secrets-optional) enabled, send `X-Hookd-Secret`
to choose the owner; without it, the response gains a top-level `secret` (next
to the hook fields, or next to `hooks`) that the server never returns again.

**Request (one hook per entry, each with its own metadata):**
```bash
curl -X POST https://hookd.domain.tld/register \
  -H "X-API-Key: YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"hooks": [
        {"ttl": "7d", "metadata": {"endpoint_id": "e_412", "param": "bio"}},
        {"ttl": "7d", "metadata": {"endpoint_id": "e_413", "param": "name"}}
      ]}'
```

The response is always `{"hooks": [...]}`, in request order. Up to 500 entries;
each takes the same `ttl` and `metadata` rules as above, and `hooks` cannot be
combined with `count`, `ttl` or `metadata`. The batch is all or nothing: an
invalid entry (reported as `hooks[i]: ...`) or a batch that would exceed
`long_lived.max_hooks` creates no hook at all.

#### GET /hooks

List every long-lived hook, without its interactions, oldest first — to
rebuild a client's hook list after it lost local state. Authenticated.

```bash
curl "https://hookd.domain.tld/hooks?metadata.run_id=0f3a" \
  -H "X-API-Key: YOUR_TOKEN"
# {"hooks": [{"id": "abc123", "dns": "...", "expires_at": "...", "metadata": {"run_id": "0f3a"}}]}
```

**Metadata filter:** each `metadata.<key>=<value>` parameter keeps only hooks
whose top-level metadata `key` holds `value`. Strings compare as-is, numbers
and booleans by their JSON text (`42`, `true`); nested objects never match.
Several parameters must all match. The same filter applies to `GET /activity`.

#### GET /activity

List the long-lived hooks that currently have pending interactions, so you can
discover which fired without polling each one. Authenticated; mutates nothing.
Accepts the `metadata.<key>=<value>` filter described under `GET /hooks`, so
several workers sharing a server each see only their own hooks.

**Request:**
```bash
curl https://hookd.domain.tld/activity \
  -H "X-API-Key: YOUR_TOKEN"
```

**Response:**
```json
{
  "hooks": [
    {
      "hook": { "id": "abc123", "expires_at": "2025-10-08T10:30:00Z", "metadata": {"field": "profile.bio"} },
      "pending_count": 3,
      "last_interaction_at": "2025-10-03T14:12:00Z",
      "last_seq": 7
    }
  ]
}
```

`pending_count` counts interactions not yet drained or acknowledged; a hook
whose `last_seq` does not exceed your cursor has nothing new.

#### GET /poll/:id

Retrieve and delete interactions for a single hook (see
[Cursor reads](#cursor-reads-and-acknowledgement) for the non-destructive form). For a hook registered with
metadata, the response also echoes it under `metadata`.

**Request:**
```bash
curl https://hookd.domain.tld/poll/abc123 \
  -H "X-API-Key: YOUR_TOKEN"
```

**Response:**
```json
{
  "interactions": [
    {
      "id": "int_xyz789",
      "seq": 1,
      "type": "dns",
      "timestamp": "2025-10-01T10:31:15Z",
      "source_ip": "1.2.3.4",
      "data": {
        "qname": "abc123.hookd.domain.tld",
        "qtype": "A"
      }
    },
    {
      "id": "int_abc456",
      "seq": 2,
      "type": "http",
      "timestamp": "2025-10-01T10:32:00Z",
      "source_ip": "5.6.7.8",
      "data": {
        "method": "POST",
        "path": "/callback",
        "headers": {
          "User-Agent": "curl/7.68.0"
        },
        "body": "payload data"
      }
    }
  ]
}
```

#### Cursor reads and acknowledgement

Draining deletes interactions before the client has stored them; if the client
crashes in between, they are gone. A cursor read avoids this: every interaction
carries a `seq` that increases per hook, `GET /poll/:id?after=<seq>` returns the
interactions past it without deleting anything, and the client acknowledges
with `DELETE /poll/:id?through=<seq>` once its own write has committed.

```bash
curl "https://hookd.domain.tld/poll/abc123?after=0" -H "X-API-Key: YOUR_TOKEN"
# {"interactions": [{"id": "...", "seq": 1, ...}, {"id": "...", "seq": 2, ...}], "dropped_through": 0}

curl -X DELETE "https://hookd.domain.tld/poll/abc123?through=2" -H "X-API-Key: YOUR_TOKEN"
# {"acknowledged": 2}
```

Unacknowledged interactions still count against `eviction.max_per_hook` (and,
for ephemeral hooks, `eviction.interaction_ttl`). When eviction drops them,
`dropped_through` reports the highest `seq` lost: a value above your cursor
means interactions were never read.

Batch forms (`POST /read`, `POST /ack`) take a map of hook ID to seq, up to
1000 entries. A failed storage operation returns 500 (or a per-hook `error` in
batch), never an empty success, so retry rather than advance the cursor:

```bash
curl -X POST https://hookd.domain.tld/read -H "X-API-Key: YOUR_TOKEN" \
  -d '{"after": {"abc123": 2, "def456": 0}}'
curl -X POST https://hookd.domain.tld/ack -H "X-API-Key: YOUR_TOKEN" \
  -d '{"through": {"abc123": 5}}'
# {"results": {"abc123": {"acknowledged": 3}}}
```

#### POST /poll

**Batch poll** - Retrieve and delete interactions for multiple hooks in a single request.

**Request:**
```bash
curl -X POST https://hookd.domain.tld/poll \
  -H "X-API-Key: YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '["abc123", "def456", "ghi789"]'
```

**Response:**
```json
{
  "results": {
    "abc123": {
      "interactions": [
        {
          "id": "int_xyz789",
          "type": "dns",
          "timestamp": "2025-10-01T10:31:15Z",
          "source_ip": "1.2.3.4",
          "data": {
            "qname": "abc123.hookd.domain.tld",
            "qtype": "A"
          }
        }
      ]
    },
    "def456": {
      "interactions": []
    },
    "ghi789": {
      "error": "Hook not found"
    }
  }
}
```

#### GET /health and GET /healthz

Public HTTP liveness probes returning `200` with `{"status":"ok"}`. Both support
`HEAD` and remain available over HTTP when the API requires HTTPS. These probes
do not check DNS, SMTP, or storage. Use the apex domain, server IP, or proxy
hostname; requests to hook subdomains are captured instead. Both are also served
on the private API listener when it is enabled — over HTTPS there, unless its
`tls` is `none`.

```bash
curl https://hookd.domain.tld/healthz
```

#### GET /metrics

Get server metrics, public by default. Set `observability.metrics_require_auth: true`
to require `X-API-Key: <server.api.auth_token>` and apply the API's HTTPS policy.
The endpoint is not mounted when `observability.metrics_enabled: false`, and is
served only on the private API listener when that one is enabled.
Override the auth setting via `HOOKD_OBSERVABILITY_METRICS_REQUIRE_AUTH` if needed.

**Request:**
```bash
curl https://hookd.domain.tld/metrics
# When metrics_require_auth is true:
curl -H "X-API-Key: YOUR_TOKEN" https://hookd.domain.tld/metrics
```

**Response:**
```json
{
  "evictions": {
    "by_strategy": {
      "expired": 2,
      "hook_expired": 1,
      "memory_budget": 0,
      "memory_pressure": 0,
      "overflow": 0
    },
    "total": 3
  },
  "hooks": {
    "active": 42
  },
  "interactions": {
    "by_type": {
      "dns": 12,
      "http": 24,
      "smtp": 3
    },
    "stored_bytes": 81920,
    "total": 39
  },
  "memory": {
    "alloc_mb": 2,
    "heap_inuse_mb": 3,
    "sys_mb": 8,
    "gc_runs": 15
  }
}
```

### Example Usage

```bash
# 1. Register a hook
RESPONSE=$(curl -s -X POST https://hookd.domain.tld/register \
  -H "X-API-Key: YOUR_TOKEN")

HOOK_ID=$(echo $RESPONSE | jq -r '.id')
HOOK_DNS=$(echo $RESPONSE | jq -r '.dns')

echo "Hook ID: $HOOK_ID"
echo "DNS: $HOOK_DNS"

# 2. Trigger DNS interaction
dig $HOOK_DNS

# 3. Trigger HTTP interaction
curl -X POST https://$HOOK_ID.hookd.domain.tld/callback \
  -d "test payload"

# 3b. Trigger SMTP interaction (when server.smtp.enabled)
#     Use the address as-is, or with any +label to tag the source.
swaks --to "$HOOK_ID+vendor@hookd.domain.tld" --server hookd.domain.tld

# 4. Poll interactions
curl -s https://hookd.domain.tld/poll/$HOOK_ID \
  -H "X-API-Key: YOUR_TOKEN" | jq
```

## CLI Options

```bash
hookd [options]

Options:
  --config PATH       Path to YAML configuration file
  --token TOKEN       Override authentication token
  --domain DOMAIN     Override server domain
  --public-ips IPS    Override the public IPv4s returned in DNS answers (comma-separated)
  --dns-port PORT     Override DNS port
  --dns-bind IP       Override the DNS listener bind address
  --http-port PORT    Override HTTP port
  --https-port PORT   Override HTTPS port
  --smtp-port PORT    Override SMTP port
  --smtp-bind IP      Override the SMTP listener bind address
  --version           Show version information
  --help, -h          Show help message

Examples:
  # Start with config file
  hookd --config /etc/hookd/config.yaml

  # Override token
  hookd --config config.yaml --token my-secret-token

  # Override ports
  hookd --config config.yaml --dns-port 53 --http-port 80
```

## Building from Source

### Prerequisites

- Go 1.24.7 or later

### Build

```bash
# Clone the repository
git clone https://github.com/JoshuaMart/hookd
cd hookd

# Install dependencies
go mod download

# Build
go build -o hookd cmd/hookd/main.go

# Run tests
go test ./...

# Run integration tests (requires root for DNS port 53)
sudo go test -tags=integration ./test/...
```

### Cross-compilation

```bash
# Linux AMD64
GOOS=linux GOARCH=amd64 go build -o hookd-linux-amd64 cmd/hookd/main.go

# Linux ARM64
GOOS=linux GOARCH=arm64 go build -o hookd-linux-arm64 cmd/hookd/main.go

# macOS
GOOS=darwin GOARCH=amd64 go build -o hookd-darwin-amd64 cmd/hookd/main.go
```

## Architecture

### Components

- **DNS Server**: Captures DNS queries on port 53 (UDP/TCP)
- **HTTP/HTTPS Server**: Captures HTTP requests with wildcard vhost
- A registered hook also accepts names with leading labels before its ID,
  such as `allowed.example.<hook-id>.hookd.example.com`. The DNS, HTTP and SMTP
  collectors associate these requests (or `anything@<name>` recipients) with
  `<hook-id>` when the first label is not itself a registered hook. Plain
  HTTP is needed for these multi-level names unless the deployment has a
  certificate covering them.
- **API Server**: REST API for hook management
- **Storage Manager**: Composite storage — in-memory for ephemeral hooks, SQLite
  for durable long-lived hooks — routed transparently by TTL and hook ID
- **Eviction System**: Multi-strategy eviction (TTL, limit, memory pressure)

### Eviction Strategies

Each strategy is pushed down into the store that owns the data, so the SQLite
store evicts with indexed SQL rather than loading everything into memory.

1. **Interactions TTL-based**: Removes ephemeral interactions older than the
   configured TTL. Long-lived interactions are retained until polled or their
   hook expires.
2. **Hook TTL-based**: Removes hooks whose `expires_at` has passed (both stores).
3. **Per-hook limit**: Enforces max interactions per hook (oldest dropped first).
4. **Memory budget**: The in-memory store counts the bytes each hook holds and
   enforces two bounds on every capture, before the data can pile up:
   - A hook never holds more than `max_hook_memory_mb`; past it, its own
     oldest interactions are dropped. With `0` (the default) the cap is 1/16th
     of the store budget, about 67 MB at the default `max_memory_mb`.
   - All hooks together hold at most 60% of `max_memory_mb`; past it, the
     heaviest hooks are cut down to a common level (oldest first) while
     lighter hooks keep everything.

   Capture traffic is anonymous, so this is what keeps a flood sent to one
   hook ID from pushing out other hooks' data. HTTP bodies still being read
   are bounded too: at most 20% of `max_memory_mb` worth of them at once. A
   request that waits more than 5 s for room is captured without its body,
   flagged `"body_skipped": true`. Dropped interactions show up
   as a gap in the cursor (`dropped_through`), in the `memory_budget` metric
   and in a warning log.
5. **Memory pressure**: A safety net for when the heap nears the limit anyway
   (the budget is an estimate; long-lived data lives on disk and is unaffected).
   - Triggers at 90% of max_memory_mb (based on heap memory in use)
   - Sheds captured data from the heaviest hooks first until memory drops
     to 80%
   - Deletes hooks (oldest first) only as a last resort, once no captured
     data is left
   - Forces garbage collection for accurate measurements

## Security

### Authentication

- Bearer token authentication for API endpoints
- Token can be configured or auto-generated
- Optional [owner secrets](#owner-secrets-optional) isolate clients sharing the token

### TLS/HTTPS

- Automatic Let's Encrypt certificate management
- Certificate caching and auto-renewal

## Monitoring

### Metrics

The `/metrics` endpoint provides:

- Active hooks count
- Total interactions (DNS + HTTP)
- Detailed memory statistics:
  - `alloc_mb`: Allocated memory still in use
  - `heap_inuse_mb`: Heap memory in use (used for eviction decisions)
  - `sys_mb`: Total memory obtained from OS
  - `gc_runs`: Number of garbage collection cycles (indicates memory activity)
- Eviction statistics by strategy

### Logs

Structured JSON logs (or text format):

```json
{
  "level": "info",
  "time": "2025-10-01T10:30:00Z",
  "msg": "hook created",
  "id": "abc123",
  "client": "1.2.3.4:12345"
}
```

## Troubleshooting

### DNS not working

- Ensure port 53 is accessible (firewall rules)
- Check DNS records are configured correctly
- Verify you have root privileges or `CAP_NET_BIND_SERVICE`

```bash
# Grant capability (alternative to root)
sudo setcap 'cap_net_bind_service=+ep' /usr/local/bin/hookd
```

### Port 53 already in use (systemd-resolved)

On hosts running `systemd-resolved`, a stub resolver listens on `127.0.0.53:53`.
Binding Hookd's DNS server to `0.0.0.0:53` (the default) collides with it, so it
is tempting to stop `systemd-resolved` — but that also removes the host's own DNS
resolution (`/etc/resolv.conf` points at the stub), which then breaks outbound
lookups such as reaching Let's Encrypt.

Instead, bind Hookd to the server's public IP so the two coexist on the same
port. `systemd-resolved` keeps `127.0.0.53:53`; Hookd owns `<public-ip>:53`:

```yaml
server:
  public_ips: ["203.0.113.7"]   # returned in DNS answers
  dns:
    bind_address: "203.0.113.7" # listen only on the public interface
```

With this, the host's resolver stays intact and Hookd needs no override of the
process-wide DNS resolver.

### Wrong IP in DNS answers (behind NAT)

If auto-detection returns a private address (`10.x`, `172.16–31.x`, `192.168.x`)
because the host is behind NAT or multi-homed, hooks will advertise an
unreachable IP. Set `server.public_ips` (or `--public-ips`) to the real public
address.

`server.public_ip` was replaced by the `server.public_ips` list in server v3;
a configuration (or `HOOKD_SERVER_PUBLIC_IP`) that still sets it is refused at
startup.

### HTTPS certificate issues

- Ensure port 80 is accessible (needed for Let's Encrypt challenge)
- Check domain DNS points to the server
- Verify cache directory has write permissions

```bash
sudo mkdir -p /var/lib/hookd/certs
sudo chown hookd:hookd /var/lib/hookd/certs
```

### Memory issues

- Reduce `max_memory_mb` in config
- Lower `interaction_ttl` and `hook_ttl` to evict faster
- Decrease `max_per_hook` limit
- Lower `max_hook_memory_mb` or `max_interaction_body_bytes`

### Check logs

```bash
sudo journalctl -u hookd -f
```
