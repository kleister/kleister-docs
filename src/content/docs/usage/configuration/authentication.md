---
title: Authentication
description: Admin user, tokens and external identity providers
order: 40
---

## Initial administrator

```yaml
admin:
  create: true
  username: admin
  password: admin
  email: admin@localhost
```

Change these values before the first start, or disable the creation with
`create: false` once you have your own administrators.

## Tokens

```yaml
token:
  secret: ~
  expire: 1h0m0s
```

Set `token.secret` to a long random value, otherwise sessions cannot be
trusted. A good way to generate one:

```console
openssl rand -base64 32
```

## Identity providers

External providers are defined in a separate file referenced by `auth.config`:

```yaml
auth:
  config: /etc/kleister/auth.yaml
```

Kleister supports EntraID, Google, GitHub, Gitea, GitLab and generic OIDC
providers. A provider looks like this:

```yaml
providers:
  - driver: github
    name: github
    display: Sign in with GitHub
    icon: fa-brands fa-github
    callback: https://kleister.example.com/api/v1/auth/github/callback
    client_id: your-client-id
    client_secret: file:///run/secrets/github_client_secret
    admins:
      users:
        - your-username
```

Users matching the `admins` section become administrators. The callback URL has
to be registered at the provider and needs to match `server.host`. See the
[example file](https://github.com/kleister/kleister-api/blob/master/config/auth.yml)
for all drivers.

## SCIM

```yaml
scim:
  enabled: false
  token: ~
```

Enable SCIM to provision users and groups from your identity provider, protected
by the configured bearer token.
