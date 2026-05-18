# primos-deploy Config: 3+3 Infra Cluster

**Topology**: 3 servers (HA) + 3 workers + monitoring infrastructure
**Bootstrap**: ArgoCD + cert-manager + infra stack

## ⚠️ Demo Project

This configuration uses **demonstration encryption keys**.
Secrets are encrypted with publicly known keys for exploration purposes.

## Quick Start

```bash
# Automatic deployment (via primos-deploy-connect)
# server-init pipeline handles everything automatically
```

## Nodes

| Role | IP |
|------|----|
| Server 1 (apiServerEndpoint) | 10.200.0.10 |
| Server 2 | 10.200.0.11 |
| Server 3 | 10.200.0.12 |
| Worker 1 | 10.200.0.20 |
| Worker 2 | 10.200.0.21 |
| Worker 3 | 10.200.0.22 |

## Create Real Project

```bash
primos-deploy project create-from-demo
```
Generates real keys, requires new passwords, creates a clean project.
