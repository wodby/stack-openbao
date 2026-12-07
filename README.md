# OpenBao application stack for Kubernetes on Wodby

Deploy OpenBao, the open-source, Vault-compatible secrets manager, on Kubernetes with Wodby.

This repository defines the Wodby stack manifests and default service
composition for OpenBao.

<!-- wodby:generated:start -->

## Stack contract

- [OpenBao stack on Wodby](https://wodby.com/stacks/openbao)
- [Browse Wodby application stacks](https://wodby.com/stacks)
- [OpenBao stack guide](https://wodby.com/docs/2.0/stacks/catalog/openbao/)
- [Wodby stack documentation](https://wodby.com/docs/2.0/stacks/)
- [Stack manifest reference](https://wodby.com/docs/2.0/stacks/template/)

## Service definitions

- [OpenBao service](https://github.com/wodby/service-openbao)

## What's included

| Component / service | Default configuration |
| --- | --- |
| OpenBao<br>`openbao` | required; enabled by default; volumes: `data` 5 GB |

Enabled optional services are selected by default but can be excluded when an
app is created. Disabled optional services are available but not selected by
default. Required services cannot be excluded.

## Validate the stack manifest

```bash
wodby stack validate-manifest stack.yml --org <org-id>
```

<!-- wodby:generated:end -->

## Sign in to OpenBao

Set the **Admin password** when you create the app. OpenBao initializes and unseals itself on the first deployment;
sign in to the web UI at the `openbao` service's HTTPS domain with the **Username** method, user `admin`. A KV version 2
secrets engine is ready at `secret/`. See the
[OpenBao stack guide](https://wodby.com/docs/2.0/stacks/catalog/openbao/).

OpenBao unseals itself with a key Wodby generates for the service, so it starts without manual unsealing. Wodby doesn't
back up OpenBao: save Raft snapshots with `bao operator raft snapshot save`.
