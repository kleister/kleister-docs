---
title: Configuration
description: How to configure the Kleister API server
order: 10
---

Kleister can be configured via a YAML configuration file, environment variables
or flags. The packages ship a commented example at `/etc/kleister/api.yaml`.

## Environment variables

Every key of the configuration file maps to an environment variable with the
prefix `KLEISTER_API_`, nested keys are joined by underscores:

| Config key        | Environment variable           |
| ----------------- | ------------------------------ |
| `server.host`     | `KLEISTER_API_SERVER_HOST`     |
| `database.driver` | `KLEISTER_API_DATABASE_DRIVER` |
| `upload.path`     | `KLEISTER_API_UPLOAD_PATH`     |
| `token.secret`    | `KLEISTER_API_TOKEN_SECRET`    |

Secrets can be loaded from a file with `file://path/to/secret` or provided
base64 encoded with `base64://...` instead of passing them in plain text.

## Full example

```yaml
server:
  addr: 0.0.0.0:8080
  host: http://localhost:8080
  root: "/"
  cert: ~
  key: ~
  docs: true

metrics:
  addr: 0.0.0.0:8000
  token: ~
  pprof: false

logs:
  level: info
  pretty: true
  color: true

cleanup:
  enabled: true
  interval: 30m
```

The sections for the [server](/usage/configuration/server/),
[database](/usage/configuration/database/),
[uploads](/usage/configuration/uploads/) and
[authentication](/usage/configuration/authentication/) are described on their
own pages.
