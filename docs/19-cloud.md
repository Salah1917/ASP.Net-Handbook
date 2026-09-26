# 19. Cloud: Azure / AWS / GCP

Your app is containerized (Topic 17) and real-time (Topic 18) — but it still runs on *your* hardware. Production apps live in the **cloud**, where someone else owns the servers and you rent exactly what you need. The three big providers — **Azure, AWS, and GCP** — all host .NET apps perfectly well. This topic covers what the cloud actually is, what each provider offers, and how to publish your ASP.NET Core app to any of them.

---

## The Cloud Mental Model

Different cloud services remove different amounts of work from your plate:

| Model | You Manage | Cloud Manages | Example |
|-------|-----------|---------------|---------|
| **IaaS** (Infrastructure as a Service) | OS, runtime, app | Physical servers, networking | AWS EC2, Azure VMs |
| **PaaS** (Platform as a Service) | App + data only | OS, runtime, scaling, patching | Azure App Service, AWS Elastic Beanstalk |
| **SaaS** (Software as a Service) | Nothing | Everything | Gmail, Office 365 |

As a .NET developer you'll spend most of your time on the **PaaS** tier — Azure App Service is the poster child: you deploy your app, and the platform handles the OS, the .NET runtime, TLS certificates, and scaling.

**The region** is the first decision you make: a physical data-center location (e.g. `eastus`, `eu-north-1`, `europe-west1`). Choose the region closest to your users — that's where your app's data lives.

---

## Choosing a Provider

| | **Azure** | **AWS** | **GCP** |
|--|-----------|--------|---------|
| Native .NET support | **First-class** (Microsoft's own cloud) | Excellent — ASP.NET on Linux containers | Good |
| App hosting | App Service, Container Apps, AKS | EC2, ECS, EKS, Beanstalk | Cloud Run, GKE, Compute Engine |
| Object storage | Blob Storage | S3 | Cloud Storage |
| Managed database | Azure SQL, Cosmos DB | RDS, Aurora, DynamoDB | Cloud SQL, Firestore |
| Serverless | Azure Functions | Lambda | Cloud Functions |
| Best if... | You're a .NET shop (natural fit) | Largest ecosystem, deepest docs | You need Google services (BigQuery, etc.) |

**The honest guidance for a .NET developer:** Azure is the least-surprise choice — same company, native tooling in Visual Studio, and every .NET tutorial (including the roadmap's own) uses it. But skills transfer: learn the *concepts* once (hosting, storage, databases), and each provider is mostly renaming + reconfiguring the same ideas.

---

## Azure — The .NET-Native Path

### App Service (PaaS)

App Service is how most ASP.NET Core apps get deployed. The entire flow in four commands (Azure CLI):

```bash
# 1. Log in
az login

# 2. Create a resource group + App Service plan
az group create --name myapp-rg --location eastus
az appservice plan create --name myapp-plan --resource-group myapp-rg --sku B1 --is-linux

# 3. Create the web app (Linux + .NET 8)
az webapp create --name my-app-name --plan myapp-plan --resource-group myapp-rg \
  --runtime "DOTNET|8.0"

# 4. Deploy from a local folder (the published output)
az webapp deploy --name my-app-name --resource-group myapp-rg --src-path ./publish
```

Or deploy the Docker image from Topic 17 instead — App Service runs containers just as easily. After deployment you get `https://my-app-name.azurewebsites.net` with TLS for free.

### Storage (Blob Storage)

Files that don't live in your database — images, uploads, exports — go in **Blob Storage** (AWS's S3 equivalent):

```bash
az storage account create --name mystorageaccount --resource-group myapp-rg --sku Standard_LRS
az storage container create --name uploads --account-name mystorageaccount
```

```csharp
// Upload a file from your app (connection string from the portal / config)
var client = new BlobContainerClient(connectionString, "uploads");
await client.CreateIfNotExistsAsync();
await client.UploadBlobAsync($"orders/{orderId}.pdf", stream);
```

### Databases

- **Azure SQL Database** — SQL Server in the cloud, managed (backups, scaling, security handled).
- **Cosmos DB** — a global, NoSQL database for multi-region, high-scale apps.
- **Azure Cache for Redis** — managed Redis (you'll meet Redis properly in Topic 22).

---

## AWS — The Same Ideas, Different Names

| Concept | AWS Name | Nice-to-Know |
|---------|----------|--------------|
| Virtual machine | **EC2** | Full control — you manage everything (IaaS) |
| Object storage | **S3** | The de-facto standard for file storage |
| Managed database | **RDS** | RDS supports SQL Server as one of its engines |
| Serverless | **Lambda** | Run a function without any server at all |
| Container orchestration | **ECS / EKS** | EKS = managed Kubernetes (Topic 25) |

A serverless example — **Lambda**, which you can write in C#:

```bash
# Publish the function, then create/update it in AWS
dotnet publish -c Release -o ./publish
aws lambda create-function --function-name my-function \
  --runtime dotnet8 --handler MyFunction::MyFunction.Function::FunctionHandler \
  --role arn:aws:iam::123456789012:role/lambda-execute --zip-file fileb://function.zip
```

The pattern to remember: **EC2 = rent a machine, S3 = store files, RDS = database, Lambda = code without a machine.**

---

## GCP — Core Services

| Concept | GCP Name |
|---------|----------|
| App hosting (PaaS) | **Cloud Run** — run a container without managing servers (very simple) |
| Virtual machine | **Compute Engine** |
| Object storage | **Cloud Storage** |
| Managed database | **Cloud SQL** (supports SQL Server + PostgreSQL) |
| Serverless | **Cloud Functions** |

GCP's standout play for .NET: **Cloud Run**, where you hand it the Docker image from Topic 17 and it runs + scales it on demand:

```bash
gcloud run deploy my-app --image gcr.io/my-project/bookstore:latest --platform managed --allow-unauthenticated
```

---

## Publishing Your App — The Common Shape

Whatever the provider, publishing follows the same shape you already know from Topic 17:

1. **Build the app** — `dotnet publish -c Release` or build your Docker image.
2. **Choose the target** — a platform (App Service / Cloud Run / Beanstalk) or a container service (AKS / EKS / GKE).
3. **Deploy** — CLI command, portal, or (later, Topic 26 CI/CD) automatically from GitHub.
4. **Configure** — connection strings and secrets via the platform's config store, *not* hardcoded (Topic 06's `appsettings` + env vars, now managed in the cloud portal).
5. **Verify** — hit your HTTPS URL, check logs (App Service / CloudWatch / Cloud Logging).

Once you've deployed to **one** provider, the second and third are mapping exercises — same app, different console.

---

## Understanding Cloud Costs

The #1 fear for newcomers — and it's justified if you ignore it:

- **Pay-as-you-go** — you pay for what you use; an idle VM still charges, a serverless function charges per run.
- **Free tiers** — every provider has generous free tiers (Azure free account with `F1` App Service plan, AWS free tier with 750 EC2 hours/month, GCP free tier). Your handbook projects fit entirely inside free tiers.
- **The classic bill-shock** — leaving a paid VM running overnight you meant to delete. *Always* delete resources you're not actively using (`az group delete`, `terraform destroy` in Topic 26).
- **Regions affect price** — same service costs differently in different regions.

Rule of thumb: if a tutorial says "this will cost money", do it, verify the estimate, and delete right after. Every provider has a **cost estimator** page — use it before creating anything.

---

## Practice Checkpoint

1. **Pick one provider** — Azure is the natural starting point for .NET (free tier).
2. **Publish locally first** — `dotnet publish -c Release` and confirm the output runs.
3. **Deploy to App Service** — follow the four `az` commands above; open your `azurewebsites.net` URL.
4. **Connect storage** — upload a file via Blob Storage from your app; download it back.
5. **Move the database** — point your EF Core connection string at a managed DB.
6. **Compare providers on paper** — write down EC2/S3/RDS and Compute Engine/Cloud Storage/Cloud SQL as Azure equivalents; you now "know" three clouds.
7. **Cost discipline** — find the cost-estimator page for your provider and estimate your current project at 0¢.
8. **Clean up** — delete the resource group (`az group delete --name myapp-rg --yes --no-wait`) and confirm nothing is still running.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Cloud with Moe 1 | Excellent Azure track — take either 1 or 2 | Free | [YouTube](https://www.youtube.com/playlist?list=PLczK3J2J4clmeh328CC13dJrcALcSFZFb) |
| Cloud with Moe 2 | Excellent Azure track — take either 1 or 2 | Free | [YouTube](https://www.youtube.com/playlist?list=PLczK3J2J4cllPvlmb8p6bl01KVNWVO-G4) |
| The Cloud Warrior 1 | Azure, in depth | Free | [YouTube](https://www.youtube.com/playlist?list=PLWrQ4RB52oUogSoGe7ZLSuBcLFmwdpgQo) |
| The Cloud Warrior 2 | Azure, in depth | Free | [YouTube](https://www.youtube.com/playlist?list=PLWrQ4RB52oUonRFybNC3qleCuNTfUGk5t) |
| CloudKode | AWS — take one track, both are solid | Free | [YouTube](https://www.youtube.com/playlist?list=PLZmPGUyBFvUqo76bXGnXq9EofsaV2d8K5) |
| Cloud Simplified | AWS — take one track, both are solid | Free | [YouTube](https://www.youtube.com/playlist?list=PLJZLxa-J0VZSEVmKS8HQQoi09yB6IHigK) |
| Mazen Bassiouny | GCP — highly rated course | Free | [YouTube](https://www.youtube.com/playlist?list=PLUMFBjy3l_-p4DMPYHsdzr_Jeu85uc0Bl) |

---

## What Comes Next

So far you've mastered *technical* architecture — layers, slices, containers, and now the cloud. **DDD (Domain-Driven Design)** is a different kind of architecture: modeling the *business itself* — so your code speaks the same language as the domain experts and survives real-world business complexity.

[→ 20. DDD](../20-ddd.md)