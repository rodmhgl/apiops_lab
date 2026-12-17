# APIOps Lab

Terraform for a self-contained [APIOps](https://github.com/Azure/apiops) lab on
Azure API Management (APIM) and Azure DevOps. Originally built for a lunch and learn.
For lab use only, not production.

| Directory | Creates |
| --- | --- |
| `apiops_infra/` | Dev and prd environments, each with a resource group, APIM instance, Colors API and web containers (ACI), and public DNS records |
| `devops_agents/` | Azure DevOps project, repo, pipelines, variable group, service connection and `Prod` approval, plus a self-hosted agent on ACI |
| `devops_agents/image/` | Source for the agent container image |

## How it works

- **Run Extractor** (manual, self-hosted agent) exports the dev APIM configuration
  and opens a pull request against `main`.
- **Run Publisher** (on changes to `main`, Microsoft-hosted agent) publishes to dev,
  then to prd after approval, applying `configuration.prod.yaml`.

The Azure DevOps repo is imported from
[apiops_starter_repo](https://github.com/rodmhgl/apiops_starter_repo).

## Prerequisites

- Terraform >= 1.6.6 and Azure CLI
- Azure rights to create resources and role assignments (e.g. Owner), and
  Entra ID rights to register applications
- An existing public Azure DNS zone
- An Azure DevOps organization with:
  - a personal access token able to manage projects, repos, pipelines, agent pools,
    service connections, and permissions
  - an Artifacts feed with the same name as the organization
  - Microsoft-hosted pipeline capacity for the publisher

## Deploy

Sign in with `az login` and select the target subscription.

### 1. API infrastructure

Create `apiops_infra/terraform.tfvars`:

```hcl
dns_subscription_id     = "<subscription-id>"
dns_zone_name           = "example.com"
dns_resource_group_name = "<dns-resource-group>"
publisher_email         = "you@example.com"
publisher_name          = "Your Name"

# Optional: Consumption tier (the default is Developer_1)
# sku       = "Consumption"
# sku_count = 0
```

```bash
cd apiops_infra
terraform init
terraform apply
terraform output
```

APIM names are globally unique, so you will probably need to change `prefix`
(default `apiops`).

### 2. Azure DevOps

Create `devops_agents/terraform.tfvars`:

```hcl
location           = "eastus"
ado_org_name       = "<organization>"
ado_principal_name = "you@example.com"

# Required if you changed prefix; use the outputs from step 1
# apim_dev_name                = "..."
# apim_prd_name                = "..."
# apim_dev_resource_group_name = "..."
# apim_prd_resource_group_name = "..."
```

```bash
cd ../devops_agents
read -rs TF_VAR_ado_token && export TF_VAR_ado_token
terraform init
terraform apply
```

### 3. Update the imported repo

In the `apiopsdemo` repo, replace the starter values with yours:

- `configuration.prod.yaml`: APIM name and `colors-*-prd` URLs
- `artifacts/apis/colors-api/`: dev backend URL and APIM hostname
- `artifacts/named values/environment/`: dev web URL
- `tools/pipelines/run-extractor.yaml`: default APIM and resource group names

## Try it

1. Change an API in the dev APIM instance.
2. Run **Run Extractor**, then review and merge its pull request.
3. Watch **Run Publisher** deploy to dev, then approve `Prod`.
4. Compare `colors-web-dev.<zone>` with `colors-web-prd.<zone>`.

## Security

- State is local and contains the access token in plain text. Do not share or commit it.
- The agent identity has Contributor on the whole subscription. Use a sandbox.

## Clean up

Run `terraform destroy` in `devops_agents/`, then in `apiops_infra/`.
