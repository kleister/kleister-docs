---
title: Usage
description: Start Kleister and sign in for the first time
order: 1
---

If you have not installed Kleister yet, start with the
[installation documentation](/install/).

## Start the server

```console
kleister-api server
```

The web UI and the API are available at
[http://localhost:8080](http://localhost:8080). With the default configuration
Kleister uses a SQLite database and stores the uploads on the local filesystem.

## First sign in

On the first start Kleister creates an initial administrator:

| Setting  | Default           |
| -------- | ----------------- |
| Username | `admin`           |
| Password | `admin`           |
| Email    | `admin@localhost` |

> **Change this!** Set your own credentials and a random token secret before
> you expose Kleister to any network, see the
> [authentication](/usage/configuration/authentication/) settings.

## Commands

```console
kleister-api server            # start the integrated server
kleister-api health            # perform health checks
kleister-api database migrate  # execute database migrations
kleister-api database rollback # rollback database migrations
kleister-api database cleanup  # cleanup expired content
kleister-api gen cert          # generate SSL certificates
kleister-api -h                # show all commands and flags
```

## Operations

- **Metrics** are exposed on `0.0.0.0:8000` and can be protected with a token.
- **API documentation** is served by the server itself unless you disable
  `server.docs`.
- **Cleanup** of expired content runs periodically in the background, see
  `cleanup.interval`.

Continue with the [configuration](/usage/configuration/) to adjust Kleister to
your environment.
