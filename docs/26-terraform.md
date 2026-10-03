# 26. Terraform

Kubernetes (Topic 25) declared *containers* as code. But the infrastructure under them — resource groups, databases, VMs, load balancers, DNS — is still created by clicking portals (Topic 19). **Terraform** applies the same declarative idea to **infrastructure itself**: you write what you want in `.tf` files, and Terraform creates, updates, and destroys cloud resources (Azure, AWS, GCP) to match. Infrastructure becomes **code**: reviewed, versioned, reproducible.

---

## Infrastructure as Code (IaC)

The problem Terraform solves: click-built infrastructure is invisible and unreproducible.

| Clicking the portal | Terraform |
|---------------------|-----------|
| Someone clicked "create", no one knows how | The `.tf` file *is* the record |
| "Works on the staging account, can't rebuild it" | `terraform apply` rebuilds it identically |
| Change = guessing what's affected | **Plan** shows you exactly what will change *before* applying |
| Delete = hunting through the portal | `terraform destroy` removes what the file declares |
| Inconsistent environments | Dev/staging/prod = same file, different variables |

The two IaC families: **Terraform** (declarative, provider-agnostic — Azure/AWS/GCP/Kubernetes all in one tool) and **cloud-native** (ARM/Bicep on Azure, CloudFormation on AWS — locked to one provider). Terraform wins on portability — learn it once, use it everywhere.

---

## Terraform Fundamentals

Terraform works in four steps: **init → plan → apply → destroy**.

```hcl
# main.tf — "I want this to exist"
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "app" {
  name     = "bookstore-rg"
  location = "eastus"
}
```

```bash
terraform init      # downloads the providers
terraform plan      # shows: "+ create bookstore-rg" (nothing applied yet)
terraform apply     # creates the resource group — the exact "what will happen" was reviewed
```

The core concepts:

| Concept | What It Is |
|---------|-----------|
| **Provider** | A plugin for one platform (Azure, AWS, GCP, Kubernetes, ...) |
| **Resource** | One thing to create — `azurerm_resource_group`, `aws_s3_bucket`, `google_storage_bucket` |
| **State** | Terraform's map of reality (`terraform.tfstate`) — what exists vs what's declared |
| **Plan** | The diff between current state and desired state — *always review it before apply* |
| **Destroy** | Removes the resources the file declares |

---

## Variables, Outputs & the Production Pattern

Hardcoding values is an anti-pattern — the same file should deploy to dev and prod by changing *variables*:

```hcl
variable "environment" {
  type        = string
  description = "dev | staging | prod"
}

resource "azurerm_resource_group" "app" {
  name     = "bookstore-${var.environment}-rg"
  location = "eastus"
}

output "resource_group_name" {
  value = azurerm_resource_group.app.name
}
```

```bash
terraform apply -var environment=dev     # bookstore-dev-rg
terraform apply -var environment=prod    # bookstore-prod-rg
```

**Secrets rule (same as everywhere):** never put passwords in `.tf` files — reference them from a secret store so they never land in the state file or git.

---

## Terraform + Kubernetes + .NET — The Whole Stack

Terraform's superpower: it manages *every layer* with one tool — the cloud resources your app needs, and (via its Kubernetes provider) the deployment itself:

```hcl
# Managed database on Azure
resource "azurerm_mssql_server" "db" {
  name                         = "bookstore-sql-${var.environment}"
  resource_group_name          = azurerm_resource_group.app.name
  location                     = azurerm_resource_group.app.location
  version                      = "12.0"
  administrator_login           = "sqladmin"
  administrator_login_password = var.db_password
}

# Managed Kubernetes cluster (AKS — Topic 19's Azure + Topic 25's K8s)
resource "azurerm_kubernetes_cluster" "k8s" {
  name                = "bookstore-aks"
  location            = azurerm_resource_group.app.location
  resource_group_name = azurerm_resource_group.app.name
  dns_prefix          = "bookstore"

  default_node_pool {
    name       = "default"
    node_count = 2
    vm_size    = "Standard_D2s_v3"
  }

  identity {
    type = "SystemAssigned"
  }
}

# Tell Kubernetes what to run (same YAML ideas as Topic 25, now as code)
resource "kubernetes_deployment" "api" {
  metadata { name = "bookstore-api" }
  spec {
    replicas = 3
    selector { match_labels = { app = "bookstore-api" } }
    template {
      metadata { labels = { app = "bookstore-api" } }
      spec {
        container {
          image = "yourname/bookstore:latest"
          name  = "api"
          port  { container_port = 8080 }
        }
      }
    }
  }
}
```

The workflow on a real team: **edit `.tf` → PR → `terraform plan` reviewed → `terraform apply` in CI** → database, cluster, and deployment all converge. The old ritual — "click here, pray in production" — becomes a reviewed, repeatable diff.

---

## Terraform vs Kubernetes — Who Does What

A common source of confusion:

| | Terraform | Kubernetes |
|--|-----------|------------|
| Layer | **Infrastructure** — cloud resources (VMs, DBs, networks) | **Containers** — pods, deployments, services |
| Language | HCL (`.tf` files) | YAML manifests |
| Provider-agnostic | Yes — Azure/AWS/GCP/all three at once | Yes — any cloud, any machine |
| Mindset | "Provision the cluster and database" | "Run my containers on that cluster" |

They overlap on Kubernetes objects (both can declare a deployment) — the pragmatic split: **Terraform provisions the cluster and database; Kubernetes manages what runs inside.** And Terraform even calls Kubernetes as a provider, which is how the example above works.

---

## The Honest Guidance

- **Master the loop first** — `init → plan → apply → destroy` on one resource (a resource group). The entire tool is that loop, scaled up.
- **State is precious** — `terraform.tfstate` is your source of truth; keep it in remote storage (Azure Storage / S3) with locking, *never* just locally, once you're on a team.
- **Plan before every apply** — `plan` is free; `apply` of the wrong thing isn't. Teams gate on the plan diff.
- **Keep it boring** — the less magic in your `.tf`, the easier it is to review and debug. Start with the 3-5 resources your app genuinely needs.

---

## Practice Checkpoint

1. **Install** — install Terraform, `terraform -version`.
2. **First resource** — write `main.tf` for a resource group; run `terraform init` and `terraform plan` (see the `+ create` diff).
3. **Apply** — `terraform apply`; confirm the resource exists in the portal/CLI.
4. **Variables** — add the `environment` variable; apply for `dev` and `prod`; see two groups.
5. **Outputs & destroy** — add an output, then `terraform destroy`; confirm everything is gone (cost discipline from Topic 19!).
6. **A managed database** — add `azurerm_mssql_server` to the file and apply; connect your app to it.
7. **Kubernetes as code** — add your Topic 25 deployment via the Kubernetes provider in the same apply.
8. **The team loop** — write 3 sentences describing how `plan` + review + `apply` replaces click-based deploys on a team.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Source | Notes | Cost | Link |
|--------|-------|------|------|
| Codographia | Study either course — both are good, pick what suits you | Free | [YouTube](https://www.youtube.com/playlist?list=PLX1bW_GeBRhBIT9-Nyt4_osatqokaN8ae) |
| CloudKode | Study either course — both are good, pick what suits you | Free | [YouTube](https://www.youtube.com/watch?v=Op5jZTQaUgo) |

---

## What Comes Next

Everything so far assumed you were building *one* application — however well-architected. **Microservices** is where that assumption is deliberately questioned: splitting a system into independently deployable services, with all the power — and all the pain — that brings.

[→ 27. Microservices](../27-microservices.md)