---
title: Uploads
description: Store uploaded mods on the filesystem or S3
order: 30
---

Uploaded mods and assets are stored on the local filesystem by default.

```yaml
upload:
  driver: file
  path: /var/lib/kleister/uploads/
  perms: "0755"
```

## S3 compatible storage

```yaml
upload:
  driver: s3
  endpoint: https://s3.example.com
  bucket: kleister
  region: us-east-1
  access: file:///run/secrets/s3_access
  secret: file:///run/secrets/s3_secret
  pathstyle: false
  proxy: true
```

| Key         | Description                                                        |
| ----------- | ------------------------------------------------------------------ |
| `driver`    | `file` or `s3`                                                     |
| `proxy`     | Serve files through Kleister instead of redirecting to the storage |
| `pathstyle` | Use path style addressing, required by some S3 compatible services |
