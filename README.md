# Terraform Fmt Check Pipeline

A small Terraform project for Azure that shows how to automatically check Terraform code quality, both in GitHub Actions and before every commit.

## What it builds

`main.tf` creates:

- an Azure resource group
- an Azure storage account

## How the checks work

| Where | What runs |
|---|---|
| **GitHub Actions** (`.github/workflows/action-terraform-verify.yml`) | On pull requests to `main` or `master`, runs `terraform fmt -check` on every changed `.tf` file and fails the check if formatting is wrong |
| **Pre-commit hook** (`.husky/pre-commit`, via [Husky](https://typicode.github.io/husky/)) | Before each commit, runs `terraform fmt -check -recursive`, `terraform validate` and `tflint` |

## Setup

You need Terraform, [TFLint](https://github.com/terraform-linters/tflint), Node.js and the Azure CLI (logged in).

```bash
npm install        # installs Husky and enables the pre-commit hook
terraform init
terraform plan
```

If a check fails, fix formatting with:

```bash
terraform fmt -recursive
```
