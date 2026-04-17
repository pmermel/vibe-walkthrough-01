# Azure Targets — vibe-walkthrough-01

Project-specific Azure resource names and deployment targets. Agents must use these
values when referencing or provisioning infrastructure for this project. Do not use
framework-level resource names in project commands.

## Resource Group

| Resource | Name |
|---|---|
| Resource group | `vibe-walkthrough-01-rg` |
| Region | `eastus2` |

## Container Registry

| Resource | Name |
|---|---|
| Azure Container Registry | `vibewalkthrough01acr` |
| Login server | `vibewalkthrough01acr.azurecr.io` |

## Container Apps

| Resource | Name | Notes |
|---|---|---|
| Managed environment | `vibe-walkthrough-01-env` | Dedicated to this project |
| Staging Container App | `vibe-walkthrough-01-staging` | Updated on push to `develop` |
| Production Container App | `vibe-walkthrough-01-prod` | Updated on merge to `main` (approval required) |
| Preview Container Apps | `vibe-walkthrough-01-pr-<N>` | Ephemeral per PR; deleted on close or TTL expiry |

## GitHub Repository

`pmermel/vibe-walkthrough-01`

## OIDC Trust

Each GitHub environment has its own Azure AD app registration and federated credential.
The OIDC token subject must match exactly for Azure login to succeed.

| GitHub Environment | OIDC Subject |
|---|---|
| `preview` | `repo:pmermel/vibe-walkthrough-01:environment:preview` |
| `staging` | `repo:pmermel/vibe-walkthrough-01:environment:staging` |
| `production` | `repo:pmermel/vibe-walkthrough-01:environment:production` |

OIDC federated credentials are provisioned by `infrastructure/oidc-federated-credential.bicep`
(called once per environment during `configure_cloud`). Secrets `AZURE_CLIENT_ID`,
`AZURE_TENANT_ID`, and `AZURE_SUBSCRIPTION_ID` are stored per GitHub environment.
