# Securing the API

The API component is an HTTP interface over `pct`. It **runs as root under gunicorn**, because `pct` requires root, and **API key authentication is off by default**.

Those two sentences together are the whole security model, so it is worth being precise about what they mean.

## What the API can do

Not only scaling. The endpoint list includes:

| Endpoint | Effect |
| --- | --- |
| `/scale/cores`, `/scale/ram` | Set cores and memory on a container |
| `/scale/storage/increase` | Grow the root filesystem |
| `/snapshot/create`, `/snapshot/list` | Snapshots |
| **`/snapshot/rollback`** | **Roll a container back, discarding everything since** |
| `/clone/create` | Clone a container |
| **`/clone/delete`** | **Delete a container** |
| `/resource/*`, `/health/check`, `/metrics`, `/routes` | Read-only |

Anyone who can reach this API unauthenticated can delete a container or roll one back. That is not a hypothetical worst case, it is two documented endpoints.

## What to configure, in order

**1. Bind to `127.0.0.1`.** The README says it and it is the most important line in the configuration. The model calls the API from the same host, so localhost is sufficient for normal operation.

**2. Turn authentication on.** API keys, sent as `X-API-Key`, compared in constant time, with `/health/check` and `/metrics` exempt so your monitoring keeps working. Off by default is a convenience for the first install, not a recommendation.

**3. Keep the rate limiting.** 120 requests per minute per IP by default, with localhost exempt so the model is never throttled. That exemption is also why localhost binding and authentication matter: the trusted path is deliberately unthrottled.

**4. If it must be reachable from elsewhere**, put it behind something that authenticates before the request arrives, and treat the host as one that exposes a root-equivalent control plane. A firewall rule is not the same as authentication.

## What is already done well

Worth knowing so you do not go looking:

- **Commands are passed to the kernel as argument lists, never through a shell.** That closes the injection class that an HTTP-to-`pct` bridge would otherwise be full of
- **Every endpoint validates before a command is built**
- **Constant-time key comparison**, which is the detail people skip
- **A health check that can actually fail**: `/health/check` probes `pct` and the configured node and returns 503 when either is broken, rather than reporting the web server's own liveness

That is a careful implementation. The defaults are the part that needs your attention, not the code.

## Monitoring it

Prometheus metrics at `/metrics`: request counts and durations, scaling actions and failures, and per-container CPU and memory allocation.

Three alerts worth having:

- **Scaling failures rising**, which usually means the API cannot reach `pct` or a container is in a state it cannot change
- **`/health/check` returning 503**
- **Scaling actions per hour spiking**, which is what a feedback loop or a misconfigured threshold looks like from outside

## The naming note

Container IDs are `lxc_id` and paths are `/resource/lxc/*`. The older `vm_id` and `/resource/vm/*` spellings are deprecated but still accepted, so existing scripts keep working. If you are writing something new, use the current names.
