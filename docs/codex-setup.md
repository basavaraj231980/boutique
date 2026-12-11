# OpenAI Codex Setup

This project uses [OpenAI Codex](https://developers.openai.com/codex) as a hands-on coding agent throughout the DevOps workflow. This guide covers the project instructions in `AGENTS.md`, Codex MCP configuration, AWS credentials, and optional skills.

## What is OpenAI Codex?

Codex is an AI coding agent available from the terminal, IDE integrations, and the ChatGPT desktop app. It can read files, run commands, write code, work with AWS and Kubernetes, and help reason about infrastructure.

In this project, Codex is used to:

- Assist with Terraform and Kubernetes configuration
- Query EKS clusters and troubleshoot pods
- Interact with AWS services such as ECR, EKS, Bedrock, and pricing
- Help write and deploy the AIOps assistant, Kira

## `AGENTS.md` — Project Instructions

Codex reads `AGENTS.md` from the project root when a session starts. The file defines project-specific rules and expectations. Nested `AGENTS.md` files can add instructions for a particular directory.

This project’s `AGENTS.md` enables safe execution mode:

```text
You are operating in safe execution mode.

Before executing any command:
- Briefly explain what you're about to do in 1–2 simple sentences.
- Use plain language and avoid jargon.
- Say why, not just what.
- Then proceed with the action.

Always prefer clear reasoning before action.
```

Add project-specific rules as needed, for example:

```markdown
# Always use the boutique namespace unless told otherwise
# Never run terraform apply without showing the plan first
# Prefer kubectl over raw AWS CLI for cluster operations
# Branch naming: feature/<name>, fix/<name>
```

## MCP servers

Model Context Protocol (MCP) servers extend Codex with tools for AWS, Terraform, Kubernetes, pricing, and other systems. Codex stores user-level MCP configuration in `~/.codex/config.toml`.

The AWS Labs servers used by this project are:

| Server | What it provides |
|---|---|
| `awslabs.eks-mcp-server` | Inspect EKS clusters, pods, deployments, services, events, logs, and manifests |
| `awslabs.terraform-mcp-server` | Run Terraform commands and search Terraform provider and module documentation |
| `awslabs.aws-pricing-mcp-server` | Look up AWS prices and estimate infrastructure and Bedrock costs |
| `awslabs.core-mcp-server` | Legacy orchestration layer; optional when servers are configured individually |

These servers require AWS credentials with permissions appropriate to the operations you request. Start with read-only permissions when possible.

## Setup steps

### 1. Install and authenticate Codex

Install Codex using the current instructions for your platform at the [Codex documentation](https://developers.openai.com/codex). For the npm-based CLI installation:

```bash
npm install -g @openai/codex
```

Verify the installation and start a session:

```bash
codex --version
codex
```

Authenticate when prompted. The exact sign-in options depend on your Codex client and OpenAI account setup.

### 2. Configure AWS credentials

The AWS MCP servers need valid credentials:

```bash
aws configure
aws sts get-caller-identity
```

Use the same default region as the EKS cluster, such as `us-east-1`. If you use SSO or a named profile, select it before starting Codex:

```bash
aws sso login --profile <profile-name>
export AWS_PROFILE=<profile-name>
export AWS_REGION=us-east-1
```

Do not place access keys directly in `AGENTS.md` or this document.

### 3. Install `uv`

`uvx` launches the AWS Labs MCP servers:

```bash
# macOS
brew install uv

# or with pip
pip install uv
```

Verify it:

```bash
uvx --version
```

### 4. Configure MCP servers

Add the following to `~/.codex/config.toml`. Replace the region and profile with your values. Codex MCP server entries are grouped under the `mcp_servers` section.

```toml
[mcp_servers.awslabs-core]
command = "uvx"
args = ["awslabs.core-mcp-server@latest"]

[mcp_servers.awslabs-core.env]
AWS_REGION = "us-east-1"
AWS_PROFILE = "default"
FASTMCP_LOG_LEVEL = "ERROR"

[mcp_servers.awslabs-terraform]
command = "uvx"
args = ["awslabs.terraform-mcp-server@latest"]

[mcp_servers.awslabs-terraform.env]
FASTMCP_LOG_LEVEL = "ERROR"

[mcp_servers.awslabs-pricing]
command = "uvx"
args = ["awslabs.aws-pricing-mcp-server@latest"]

[mcp_servers.awslabs-pricing.env]
AWS_REGION = "us-east-1"
FASTMCP_LOG_LEVEL = "ERROR"

[mcp_servers.awslabs-eks]
command = "uvx"
args = ["awslabs.eks-mcp-server@latest"]

[mcp_servers.awslabs-eks.env]
AWS_REGION = "us-east-1"
FASTMCP_LOG_LEVEL = "ERROR"
```

Alternatively, add a server through the CLI and inspect the result:

```bash
codex mcp add <server-name> -- <command> <arguments>
codex mcp list
```

The first MCP request can take longer because `uvx` may download a server package.

### 5. Install optional skills

Skills are reusable instruction packs. Codex project skills live under `.agents/skills/`; user-wide skills live under `~/.agents/skills/`. Install a skill using the source’s documented Codex command. For example, a GitHub-hosted skill can be installed for this project with:

```bash
gh skill install <owner>/<repository> <skill-name> --agent codex --scope project
```

If this project adds a Terraform skill, place it under `.agents/skills/<skill-name>/SKILL.md` and start a new Codex session.

## Verify the setup

Run these checks:

```bash
codex --version
aws sts get-caller-identity
uvx --version
codex mcp list
```

Then start Codex from the repository root:

```bash
codex
```

Ask Codex to inspect the connected MCP servers or run a read-only check such as listing pods. If a server fails:

| Problem | Fix |
|---|---|
| AWS server fails | Run `aws sts get-caller-identity` and check the selected profile |
| Wrong region | Update `AWS_REGION` in `~/.codex/config.toml` |
| `uvx` not found | Install `uv` and restart the terminal |
| First request times out | Retry after `uvx` finishes downloading the server |
| `AGENTS.md` is ignored | Start Codex from the repository root and verify the file is present |

## How Codex uses these tools in this project

| Task | MCP server |
|---|---|
| Check pod logs and health | `awslabs-eks` |
| Apply Kubernetes manifests | `awslabs-eks` |
| Run Terraform plan or validation | `awslabs-terraform` |
| Search provider documentation | `awslabs-terraform` |
| Estimate infrastructure cost | `awslabs-pricing` |
| Analyse Bedrock agent costs | `awslabs-pricing` |
| Inspect cluster and node-group information | `awslabs-eks` |

Always review Terraform plans and Kubernetes changes before allowing write operations against live AWS infrastructure.
