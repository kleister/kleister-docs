---
title: Database
description: SQLite, MySQL, MariaDB and PostgreSQL
order: 20
---

```yaml
database:
  driver: sqlite3
  address: ~
  port: ~
  username: ~
  password: ~
  name: /var/lib/kleister/kleister.sqlite3
  options: {}
```

SQLite is the default and perfectly fine for small setups. For anything bigger
use an external database:

```yaml
database:
  driver: postgres
  address: db.example.com
  port: "5432"
  username: kleister
  password: file:///run/secrets/db_password
  name: kleister
```

## Migrations

Migrations are executed by the server on startup. You can also manage them
manually:

```console
kleister-api database migrate
kleister-api database rollback
```

## Authorization storage

Kleister uses an embedded OpenFGA engine for authorization which is configured
in the `authz` section with the same keys as the database. It can also talk to a
standalone OpenFGA service by setting `authz.driver` to `external` together with
`authz.api`, `authz.store` and `authz.token`. Existing tuples can be copied
between backends with `kleister-api authz migrate`.
