# Proxmox Logging Tier

This OpenTofu root owns guest resources assigned to the `logging` tier and
their per-guest firewall settings. Shared infrastructure is managed by its
own state unit.

## State workspace

The root uses the `tf-proxmox-logging` cloud workspace. Set
`TF_CLOUD_ORGANIZATION` and `TF_CLOUD_HOSTNAME` in the execution environment;
credentials do not belong in repository files.

## Plan

The execution environment must provide access to the desired-state document,
object storage, and the Proxmox API. Initialize and review a speculative plan
with:

```sh
tofu init
tofu plan
```

This stack publishes its inventory to a tier-specific object key and does not
own shared infrastructure resources.
