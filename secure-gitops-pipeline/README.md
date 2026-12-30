# Secure GitOps pipeline

A small service deployed to the cloud through a pipeline that checks code, dependencies and infrastructure for security problems before anything ships.

## What it does
Deploy a simple application to AWS using GitOps pipeline with security scans.

Planned end state: a small containerised API on AWS, built and deployed by GitHub Actions.
Every change is scanned for leaked secrets, vulnerable dependencies and risky Terraform before it can ship,
and the running cluster is kept in sync from Git (GitOps).

## Architecture
```
code push → GitHub Actions → [secret scan · dependency scan · Terraform scan] → image build
          → container registry → GitOps sync → Kubernetes on AWS
```
_(A proper diagram gets added once the pieces exist.)_

## Repo layout

| Folder | Contents |
|---|---|
| `infra/` | Terraform for the cloud resources |
| `app/` | The small service that gets deployed |
| `.github/workflows/` | CI/CD pipeline with security scans |
| `docs/` | Proof docs for each step, plus images |

## Steps

| # | Step | Proof |
|---|---|---|
| 1 | Secure AWS account baseline | [docs/setup.md](docs/setup.md) |

## How to run it
Not runnable yet: the infrastructure and app land in the next steps.

## What broke and why
Nothing yet. This section collects real problems as they happen.
