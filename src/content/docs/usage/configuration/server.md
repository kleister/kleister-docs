---
title: Server
description: Address, TLS and metrics settings
order: 10
---

```yaml
server:
  addr: 0.0.0.0:8080
  host: https://kleister.example.com
  root: "/"
  cert: ~
  key: ~
  templates: ~
  frontend: ~
  docs: true
```

| Key                     | Description                                                   |
| ----------------------- | ------------------------------------------------------------- |
| `addr`                  | Address and port the server binds to                          |
| `host`                  | Public URL of Kleister, used to build links and callbacks     |
| `root`                  | Path prefix if you serve Kleister below a sub path            |
| `cert`, `key`           | Paths to a certificate and key to serve HTTPS directly        |
| `templates`, `frontend` | Optional paths to override the embedded templates or frontend |
| `docs`                  | Serve the API documentation                                   |

## TLS

You can terminate TLS in front of Kleister with a reverse proxy, or let Kleister
do it. A self-signed certificate for testing can be generated with:

```console
kleister-api gen cert
```

## Metrics

```yaml
metrics:
  addr: 0.0.0.0:8000
  token: ~
  pprof: false
```

Set a `token` to protect the metrics endpoint and keep `pprof` disabled unless
you are debugging.
