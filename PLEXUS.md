---
version: 0.139.1
templates: [repo-operations, updates]
ci_overlay: none
ci_strategy: github
github_org: plexus-ms-tenant
infrastructure: false
pr_reviewers: davidjalbers
tenant: plexus
update_max_age: 7
housekeeping: false
repo: ""
environments: {}
---

- The platform host (vm102) is a guest on the damage tenant's hypervisor, and its VM backups are taken there, by the damage tenant's backup server and with its key, in a namespace of their own.
  § 4 PLX-Tenancy keeps backups per tenant; both tenants have the same operator and this host holds no state, so it rides along rather than getting a backup path of its own.
  Its local mail (failed services, failed upgrades) likewise goes to the damage tenant's alerts mailbox, through that tenant's relay credentials on this host.
