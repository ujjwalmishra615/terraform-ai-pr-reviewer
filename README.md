# Terraform AI PR Reviewer

An Azure DevOps pipeline that turns Terraform plan changes into an AI-assisted infrastructure review and posts the formatted feedback to an Azure DevOps pull request. The pipeline plans and reviews only; it never runs `terraform apply`.

## The problem

Terraform plans can contain many resource changes, and risky configuration details are easy to miss during review. This project sends a filtered summary of planned changes to an AI model with a security-focused prompt, then presents its findings as a pull request comment for a human to assess.

## Architecture

```mermaid
flowchart LR
    A[Terraform changes] --> B[Azure DevOps pipeline]
    B --> C[terraform plan]
    C --> D[Terraform plan JSON]
    D --> E[Python reviewer]
    E --> F[Filter no-op, data, and marked-sensitive values]
    F --> G[Azure OpenAI]
    G --> H[Validate and format review]
    H --> I[Azure DevOps PR comment]
    I --> J[Human reviews and decides]
```

The reviewer uses `reviewer/prompt.md` to request a JSON response with a summary, risks, and a verdict. If the run has Azure DevOps pull-request context, the result is posted as a comment; otherwise, it is printed to the terminal.

## Mock demo (no Azure credentials)

The mock provider returns a canned review so you can try the output flow without calling Azure OpenAI or posting a pull request comment. From the repository root, run:

```bash
MODEL_PROVIDER=mock python3 reviewer/review_plan.py reviewer/examples/mock-plan.json
```

The example plan is synthetic and contains no credentials or real infrastructure data. The mock provider does **not** evaluate the plan; it only exercises the reviewer’s output and formatting path.

## Example review

This is a redacted, illustrative mock review—not a screenshot of a real pull request or a live model result.

![Redacted illustrative mock review](docs/images/redacted-mock-review.svg)

## Azure DevOps setup

For the full Terraform and pipeline setup walkthrough, see [SETUP_STEPS.md](SETUP_STEPS.md).

The pipeline expects these Azure DevOps variables:

| Variable | Purpose |
| --- | --- |
| `AZURE_OPENAI_ENDPOINT` | Azure OpenAI resource endpoint |
| `AZURE_OPENAI_DEPLOYMENT` | Deployed model name |
| `AZURE_OPENAI_API_KEY` | API key; store as a secret variable |

The default API version is `2025-04-01-preview`; override it with `AZURE_OPENAI_API_VERSION`. Configure an Azure Resource Manager service connection named `sc-azure-ai-project`. The pipeline YAML currently triggers on pushes to `main`; configure Azure Repos branch policies/build validation if you want it to run for pull requests.

## Security notes and limitations

- **Human approval is required.** The AI verdict is advisory and does not approve or merge a pull request.
- The pipeline runs `terraform plan`; it does not deploy infrastructure with `terraform apply`.
- The reviewer excludes data-source and no-op changes and omits top-level values Terraform marks sensitive. This is not a guarantee that every sensitive value is removed, especially in nested structures. Inspect the plan handling and test with your Terraform version before sending plans to an external model endpoint.
- A Terraform plan can contain infrastructure details. Send it only to an approved model endpoint and follow your organization’s data-handling policies.
- Keep API keys, access tokens, state files, plan files, and `.tfvars` files out of Git. Use secret variables or another approved secret store.
- The sample Terraform includes intentionally risky settings for reviewer demonstrations. Do not apply it to a real environment without reviewing and correcting those settings.
- The AI can miss risks, produce incorrect advice, or return an invalid response. Review the plan and findings independently.

## Project files

- `azure-pipelines.yml` — Terraform validation, plan generation, and Azure OpenAI review.
- `reviewer/review_plan.py` — plan reduction, model call, response formatting, and PR comment.
- `reviewer/prompt.md` — review instructions and expected response shape.
- `reviewer/examples/mock-plan.json` — synthetic plan input for the local mock demo.
