# Terraform AI PR Reviewer - Setup Steps

This project creates a read-only Terraform plan review using Azure OpenAI and posts the result to an Azure DevOps pull request.

## 1. Project structure

```text
terraform-ai-reviewer/
├── azure-pipelines.yml
├── .gitlab-ci.yml
├── infra/
│   ├── main.tf
│   ├── provider.tf
│   ├── variable.tf
│   └── value.tfvars
└── reviewer/
    ├── prompt.md
    ├── requirements.txt
    └── review_plan.py
```

## 2. Create the Azure subscription input

Add an Azure subscription ID to `infra/variable.tf` through pipeline variables or a local tfvars file.

```hcl
variable "subscription_id" {
  type = string
}

provider "azurerm" {
  features {}
  subscription_id                 = var.subscription_id
  resource_provider_registrations = "none"
}
```

Do not commit `infra/value.tfvars` or other tfvars files. `*.tfvars` is already ignored.

## 3. Add the sample Azure infrastructure

The sample infrastructure in `infra/main.tf` includes:

- A random six-character suffix.
- A data lookup for an existing Azure resource group.
- An Azure network security group.
- An Azure storage account.

## 4. Create the AI reviewer script

`reviewer/review_plan.py`:

1. Reads Terraform plan JSON.
2. Keeps only the first 50 resource changes.
3. Removes data sources and no-op changes.
4. Removes sensitive values marked by Terraform.
5. Sends the remaining changes and `reviewer/prompt.md` to Azure OpenAI.
6. Validates the response as JSON.
7. Formats the response as an Azure DevOps pull request comment.

The script supports two model providers:

```text
MODEL_PROVIDER=mock
MODEL_PROVIDER=azure-openai
```

The mock provider is useful for pipeline testing without calling Azure OpenAI.

## 5. Define the review prompt

`reviewer/prompt.md` instructs the model to:

- Use only the supplied Terraform plan data.
- Produce a JSON object with `summary`, `risks`, and `verdict`.
- Classify risks as `high`, `medium`, or `low`.
- Return `approve` or `needs-changes`.
- Say `not enough information` when the plan lacks enough evidence.

## 6. Configure Azure OpenAI pipeline variables

Add these variables to the Azure DevOps pipeline:

| Variable | Purpose |
| --- | --- |
| `AZURE_OPENAI_ENDPOINT` | Azure OpenAI resource endpoint |
| `AZURE_OPENAI_DEPLOYMENT` | Deployed model name |
| `AZURE_OPENAI_API_KEY` | Azure OpenAI API key; mark as secret |

The default API version is `2025-04-01-preview`. It can be overridden with `AZURE_OPENAI_API_VERSION`.

## 7. Configure Azure DevOps

Create or select an Azure Resource Manager service connection with the name:

```text
sc-azure-ai-project
```

The pipeline uses `SYSTEM_ACCESSTOKEN` to post comments. Enable the job's "Allow scripts to access OAuth token" setting or use the pipeline setting that exposes `System.AccessToken`.

## 8. Configure the Azure Pipeline

`azure-pipelines.yml`:

1. Triggers on changes to `main`.
2. Installs Terraform 1.17.3.
3. Runs `terraform init -backend=false`.
4. Runs `terraform fmt -check`.
5. Runs `terraform validate`.
6. Uses the Azure CLI service connection.
7. Gets the Azure subscription ID from `az account show`.
8. Runs `terraform plan -input=false -out=tfplan`.
9. Converts the plan to JSON.
10. Calls `reviewer/review_plan.py` with `MODEL_PROVIDER=azure-openai`.

The pipeline never runs `terraform apply`.

## 9. Run locally

Initialize Terraform without a remote backend:

```bash
terraform -chdir=infra init -backend=false
terraform -chdir=infra fmt -check
terraform -chdir=infra validate
```

Generate the plan:

```bash
export ARM_USE_CLI=true
terraform -chdir=infra plan \
  -input=false \
  -var-file=infra/value.tfvars \
  -out=infra/tfplan
terraform -chdir=infra show -json infra/tfplan > infra/plan.json
```

Test with the mock provider:

```bash
MODEL_PROVIDER=mock python3 reviewer/review_plan.py infra/plan.json
```

Test with Azure OpenAI:

```bash
export AZURE_OPENAI_ENDPOINT="<Azure OpenAI endpoint>"
export AZURE_OPENAI_DEPLOYMENT="<deployment name>"
export AZURE_OPENAI_API_KEY="<secret>"
export MODEL_PROVIDER=azure-openai

python3 reviewer/review_plan.py infra/plan.json
```

## 10. Pull request behavior

The AI response is formatted as a Markdown table and posted to the Azure DevOps pull request thread.

The comment includes:

- A short change summary.
- Severity, affected resource, issue, and suggested fix.
- An approve or needs-changes verdict.
- A reminder that human approval is required.

If no pull request ID is available in the environment, the script prints the comment to standard output instead.

## 11. GitLab CI configuration

`.gitlab-ci.yml` provides Terraform installation, initialization, formatting, and validation on `main`.

It does not currently run the plan or post an AI review. The Azure DevOps pipeline is the complete PR-review implementation.

## 12. Security and operational checklist

- Mark `AZURE_OPENAI_API_KEY` as secret.
- Rotate the key if it is ever committed or shared.
- Do not commit `.terraform`, tfstate, tfplan, plan JSON, or tfvars files.
- Restrict Azure service connection permissions.
- Treat the AI verdict as advisory; a human must approve the merge.
- Review the plan before deployment because the pipeline is read-only.
