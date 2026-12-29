# Terraform AI Reviewer

Reviews Terraform plans with Azure OpenAI and posts the result to Azure DevOps pull requests.
The pipeline runs a read-only Terraform plan; it never runs `terraform apply`.

## Azure DevOps pipeline variables

Add these variables to the pipeline before running it:

- `AZURE_OPENAI_ENDPOINT`: endpoint for your Azure OpenAI resource.
- `AZURE_OPENAI_DEPLOYMENT`: name of your deployed model.
- `AZURE_OPENAI_API_KEY`: API key for the resource; mark this variable as secret.

The reviewer uses API version `2025-04-01-preview` by default.

For the complete project and pipeline setup walkthrough, see [SETUP_STEPS.md](SETUP_STEPS.md).
