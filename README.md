<!-- PROJECT SHIELDS -->
<!--
*** I'm using markdown "reference style" links for readability.
*** Reference links are enclosed in brackets [ ] instead of parentheses ( ).
*** See the bottom of this document for the declaration of the reference variables
*** for contributors-url, forks-url, etc. This is an optional, concise syntax you may use.
*** https://www.markdownguide.org/basic-syntax/#reference-style-links
-->

[![Visit bito.ai][bito-shield]][bito-url]
[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![License: Proprietary][license-shield]][license-url]

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://bito.ai/product/ai-architect/">
    <img src="https://github.com/user-attachments/assets/d06b4dcf-9234-4d9a-be65-1e6f1ecfe5fa" alt="Logo" width="150">
  </a>

<h3 align="center">AI Architect</h3>

  <p align="center">
    System intelligence for your coding agents.
    <br />
    <a href="https://docs.bito.ai/ai-architect/overview"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://www.youtube.com/watch?v=qAMtZ41-xJY">View a demo</a>
    ·
    <a href="https://alpha.bito.ai/home/welcome">Signup for free</a>
    ·
    <a href="https://bito.ai/product/ai-architect/">Learn more</a>
  </p>
</div>

<br />

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of contents</summary>
  <ol>
    <li>
      <a href="#1-overview">Overview</a>
    </li>
    <li>
      <a href="#2-installation-requirements">Installation requirements</a>
    </li>
    <li>
      <a href="#3-installation-instructions">Installation instructions</a>
    </li>
    <li>
      <a href="#4-update-repository-list-and-re-index">Update repository list and re-index</a>
    </li>
    <li>
      <a href="#5-setting-up-ai-architect-mcp-in-coding-agents">Setting up AI Architect MCP in coding agents</a>
    </li>
    <li>
      <a href="#6-sso-authentication">SSO Authentication</a>
    </li>
    <li>
      <a href="#7-insights">Insights</a>
    </li>
    <li>
      <a href="#8-plugins">Plugins</a>
    </li>
    <li>
      <a href="#9-configuring-ai-architect-for-bito-ai-code-review-agent">Configuring AI Architect for Bito AI Code Review Agent</a>
    </li>
    <li>
      <a href="#10-command-reference">Command reference</a>
    </li>
    <li>
      <a href="#11-troubleshooting-guide">Troubleshooting guide</a>
    </li>
    <li>
      <a href="#12-upgrading-ai-architect">Upgrading AI Architect</a>
    </li>
    <li>
      <a href="#13-support--contact">Support & contact</a>
    </li>
  </ol>
</details>

<br />

<!-- Overview -->

## 1. Overview

Bito's **[AI Architect](https://bito.ai/product/ai-architect/)** builds a knowledge graph of your codebase — from repos to modules to APIs — delivering deep codebase intelligence to the coding agents you already use. This fundamentally changes the game for enterprises with many microservices or large, complex codebases.

Bito provides this in a completely secure fashion, with the AI Architect available on-prem if you desire, and no AI is trained on your code.

> _Click the image below to watch the demo video on YouTube._

[![See Bito's AI Architect demo](https://i.imgur.com/k8vQ31o.png)](https://www.youtube.com/watch?v=qAMtZ41-xJY "See Bito's AI Architect demo")

---

### Key capabilities

| Feature                              | Description |
|--------------------------------------|-------------|
| Grounded 1-shot production-ready code | Learns your services, endpoints, usage examples, and patterns, then feeds them to coding agents to generate production-ready code. |
| Consistent design adherence          | Ensures generated code follows your architecture patterns and coding conventions. |
| Triaging production issues           | Quickly finds root causes from errors, logs, and other signals. |
| Faster onboarding                    | Helps new engineers or AI agents understand system structure faster. |
| Enhanced documentation & diagramming | Improves documentation using internal understanding of module and API connections. |
| Smarter code reviews                 | Performs reviews with full system-wide awareness of dependencies and impacts. |

---

### AI Architect deployment, usage, and pricing

You can choose to deploy and manage AI Architect in your own infrastructure with your own LLM keys, or let Bito host and manage it in the Bito cloud. An **on-prem deployment with an LLM access key is limited to a maximum of 5 developers**.  AI Architect can be deployed in three different configurations depending on your team size, infrastructure, and management requirements:

- **Personal deployment (Free with your LLM key):** Set up AI Architect on your local machine for individual development work. You'll provide your own LLM API keys for indexing, giving you complete control over the AI models used and associated costs.

- **Team deployment (Free with your LLM key for up to 5 users):** Deploy AI Architect on a shared server within your infrastructure with HTTPS access, allowing multiple team members to connect their AI coding tools to the same MCP server. Each team member can configure AI Architect with their preferred AI coding agent while sharing the same indexed codebase knowledge graph.

- **Enterprise deployment (For teams with more than five developers, requires Bito Enterprise Plan):** Deploy AI Architect in your infrastructure, with the option to use Bito's LLM infrastructure. Please contact [support@bito.ai](mailto:support@bito.ai) to discuss a free Enterprise trial or to subscribe.

> **ℹ️ Usage & Pricing**
>
> Teams of up to five members can use AI Architect for free with their preferred coding agents by using their own LLM API keys. Larger teams require **[Bito Enterprise Plan](https://bito.ai/pricing/)**, which includes bundled LLM tokens. Further, if you want to power Bito Code Review Agent with AI Architect, you will need Bito Enterprise Plan regardless of the size of the team.
>
> An LLM API key is required. AI Architect supports **Anthropic (Claude)**, **OpenAI (GPT)**, **Google Vertex AI**, **Google Gemini**, **Azure AI**, **Novita**, **AWS Bedrock**, **Portkey**, and **Local OpenAI-compatible** (bring your own server) — configure any one as your provider.

Please contact us at [support@bito.ai](mailto:support@bito.ai) for a **free Enterprise trial** for your on-prem deployment, to subscribe to a paid plan, or to have Bito manage the AI Architect.

---

<br />

<!-- Installation requirements -->

## 2. Installation requirements

Before you start the AI Architect setup in your environment, make sure your environment meets the following requirements.

### **System requirements**

| Tier | Repositories | vCPU | Memory | Storage |
|------|--------------|------|--------|---------|
| **Minimum** | up to 25 | 12 cores | 24 GB | 500 GB |
| **Ideal** | 25 – 100 | 16 cores | 48 GB | 1.5 TB |
| **Enterprise** | 100+ | 32+ cores | 128+ GB | 2 – 4 TB+ |

> **Notes**
> - **Large repositories:** Increase memory and storage by 50% above the tier baseline when any single repository exceeds 5 GB.
> - **Indexing workload:** Indexing generates transient CPU and memory peaks above steady-state usage. The resources listed above include the headroom required to absorb these peaks; do not size below the tier minimums.
> - **Persistent storage:** Automatically configured during installation using Docker volumes or Kubernetes PersistentVolumeClaims.
> - **Production security:** Restrict access via firewall rules and front the deployment with a reverse proxy (e.g., Nginx) with HTTPS enabled.

---

### **Supported operating systems**

The AI Architect supports the following operating systems:

- macOS
- Unix-based systems
- Windows (via WSL2)

---

### **WSL2 is required for Windows users**

If you're running Windows, Windows Subsystem for Linux 2 (WSL2) must be installed before proceeding.

**To install WSL2:**

1. Open PowerShell or Command Prompt as Administrator
2. Run the following command:
```bash
   wsl --install
```
3. Set up your Ubuntu username and password when prompted

---

### **Supported deployment modes**

AI Architect supports three deployment modes. Choose the option that fits your infrastructure:

| Mode | Use case | Requirements |
|------|----------|--------------|
| **Docker (Compose)** | Single-host deployments, evaluation, smaller teams | Docker Engine and Docker Compose. [Install Docker Desktop](https://docs.docker.com/compose/install) — includes both. |
| **Kubernetes (Helm)** | Production deployments requiring high availability and horizontal scaling | A pre-configured Kubernetes cluster on your infrastructure. For testing in a single laptop or local machine, create a local cluster using KIND (Kubernetes in Docker) — see the [Kubernetes Deployment Guide](https://github.com/gitbito/ai-architect/blob/main/docs/KUBERNETES_DEPLOYMENT.md). |
| **Kubernetes (Kustomize)** | Enterprise and regulated environments that review manifests, use GitOps, or run on Amazon EKS without the install script | From release 1.10.22: a Kustomize package from [Releases](https://github.com/gitbito/ai-architect/releases) or Bito's download site (see [Download the package](docs/KUSTOMIZE_EKS_DEPLOYMENT.md#download-the-package)), applied from your own overlay. See the [Kustomize EKS Deployment Guide](docs/KUSTOMIZE_EKS_DEPLOYMENT.md). |

---

### **Bito Access Key**

You'll need a **Bito account** and a **Bito Access Key** to authenticate AI Architect. You can sign up for a Bito account at https://alpha.bito.ai, and create an access key from Settings -> Advanced Settings **[Link](https://alpha.bito.ai/home/advanced)**.

### **Git Credentials**

Required for AI Architect to read and index your repositories. Bito supports **GitHub**, **GitLab**, **Bitbucket**, and **Azure DevOps**.
- **GitHub classic Token with `repo` access**  Fine-grained tokens are not supported. [Learn more](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-personal-access-token-classic)
- **GitLab token with `api` scope)** [Learn more](https://docs.gitlab.com/user/profile/personal_access_tokens/#create-a-personal-access-token)
- **Bitbucket Access Token:** Depending on your Bitbucket setup, you may need one of the following:
    - For **Bitbucket Cloud** use **API Token**. [Learn more](https://support.atlassian.com/bitbucket-cloud/docs/create-an-api-token/)
    - For **Bitbucket Enterprise (Self-Hosted)** use **HTTP Access Token**. [Learn more](https://confluence.atlassian.com/bitbucketserver/personal-access-tokens-939515499.html)
- **Azure DevOps (cloud) Personal Access Token with `Full access`** The token must be created for the Azure DevOps organization whose repositories you want to index. [Learn more](https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate?view=azure-devops&tabs=Windows)

### **LLM Configuration**

Required for self-managed AI Architect deployments. You configure **one** LLM provider of your choice. AI Architect supports the following providers:

- **Anthropic (Claude)** — Anthropic API key
- **OpenAI (GPT)** — OpenAI API key
- **Google Vertex AI** — GCP service-account key JSON (with Vertex AI access), GCP project ID, and region (all three required); supported models: `claude-haiku-4-5@20251001` (default), `gemini-2.5-flash-lite`, `gemini-3-flash-preview` and `gemini-3.1-pro-preview`
- **Google Gemini** — Gemini API key (required); supported models: `gemini-2.5-flash-lite`, `gemini-3-flash-preview` and `gemini-3.1-pro-preview` (leave blank to use the default model)
- **Azure AI** — Azure AI API key and endpoint URL, e.g. `https://<resource>.openai.azure.com` (both required)
- **Novita** — Novita API token
- **AWS Bedrock** — AWS access key ID, secret access key, and region (all three required)
- **[Portkey](https://portkey.ai)** — gateway/proxy integration for custom configurations
- **Local OpenAI-compatible** — Connect AI Architect to your own OpenAI-compatible `/v1` endpoint, such as vLLM, Ollama, LM Studio, LocalAI, TGI, or llama.cpp, so inference stays within your network. Provide the base URL including `/v1` (for example, `https://llm.internal:8000/v1`) and the exact model name served by your endpoint — recommended model: **`claude-haiku-4.5`**. API token is optional; if required, it is sent as a Bearer token, and can be left blank for keyless local servers. The endpoint must be reachable from the AI Architect containers, so provide a resolvable DNS hostname (private-network or VPN-resolvable) rather than `localhost`, `127.0.0.1`, or `0.0.0.0`, which are not reachable from inside the containers.

To use Bito-hosted LLM instead (no LLM keys required from you), contact **[support@bito.ai](mailto:support@bito.ai)** about the [Bito Enterprise Plan](https://bito.ai/pricing/).

### **License (Kustomize deployments)**

A Kustomize install gets its license key in one of three ways, set in the overlay before the first apply:

| Your environment | Setup | Settings |
|------------------|-------|----------|
| The cluster reaches Bito | **Online** (default) | Nothing to set. The license is fetched with your Bito API key |
| No connection to Bito; a [Bito License Server](https://github.com/gitbito/bito-license-kustomize) holds your license | **License server** | `BITO_CONNECTIVITY=offline`, `BITO_LICENSE_SERVER_URL`, `BITO_WORKSPACE_ID` |
| No connection to Bito and no license server | **Offline key** | `BITO_CONNECTIVITY=offline`, then add the key Bito issues as `bito-license-key` |

Your Bito workspace ID is under **Advanced settings** after you sign in to [alpha.bito.ai](https://alpha.bito.ai/home/advance-settings).

> **Note:** The Bito License Server can also serve Bito AI Code Review Agent ([CodeReviewAgent-Kustomize](https://github.com/gitbito/CodeReviewAgent-Kustomize)). Both products must use the same Bito workspace ID. See the [Kustomize EKS Deployment Guide](docs/KUSTOMIZE_EKS_DEPLOYMENT.md) for each setup.

---

<br />

<!-- Installation instructions -->

## 3. Installation instructions

Setting up AI Architect has three main steps:
1. Download and install Bito AI Architect
2. Configuring repositories to index
3. Start the indexing process

Once the indexing is complete, you can configure AI Architect MCP server in any coding or chat agent that supports MCP. This guide will walk you through installing and setting up AI Architect in a self-hosted environment.

### Step 1- Install AI Architect

Before proceeding with the installation, ensure **Docker Desktop / Docker Service** or **Kubernetes cluster** is running on your system. If it's not already running, launch it and wait for it to fully start before continuing.

Open your terminal:
- **Linux/macOS:** Use your standard terminal application
- **Windows (WSL2):** Launch the **Ubuntu** application from the **Start menu**

Execute the installation command:
```
curl -fsSL https://aiarchitect.bito.ai/install.sh | bash
```

The installation script will:
- Download the latest Bito AI Architect package
- Extract it to your system
- Initialize the setup process

> **Installing dependencies:** The AI Architect setup process will automatically check for required tools on your system. If any dependencies are missing (such as `jq`, which is needed for JSON processing), you'll be prompted to install them. Simply type `y` and press `Enter` to proceed with the installation.

---

### Step 2- Configuration

The setup script will guide you through configuring AI Architect with your Git provider and LLM credentials. The process is interactive and will prompt you for the necessary information step by step.

#### You'll need to provide the following details when prompted:
> Refer to the [Installation requirements](#2-installation-requirements) for details on how to obtain these.
- **Deployment type** - Choose between **Docker** or **Kubernetes** based on your infrastructure requirements
- **Bito API Key** (required) - Your Bito authentication key
- **Git provider** (required) - Choose your Git provider (GitHub, GitLab, BitBucket or Azure DevOps)
- **Git Access Token** (required) - Personal access token for your Git provider
- **Enterprise Git provider domain URL** - Provide your custom domain URL if you are using enterprise/self-hosted version of Git provider (e.g., https://github.company.com).
- **LLM Keys** (required unless you have a Bito Enterprise Plan) - Choose your LLM provider and provide its credentials. Supported providers: **Anthropic (Claude)**, **OpenAI (GPT)**, **Google Vertex AI**, **Google Gemini**, **Azure AI**, **Novita**, **AWS Bedrock**, **Portkey**, or **Local OpenAI-compatible** (your own OpenAI `/v1` server).
- **Generate a secure MCP access token?** - Type `y` to generate a secure access token (recommended)
- **Configure SSO?** - Optionally enable Single Sign-On (SSO) authentication. Choose between **Bito authentication** (OAuth via your Bito workspace) or **Enterprise IdP** (SAML/OIDC via your corporate identity provider). See [SSO Authentication](#6-sso-authentication) for more details.

> **LLM Rate Limit Requirements:** To ensure stable and uninterrupted operation, the configured LLM provider must support the following minimum rate limits:
>   - **Requests Per Minute (RPM):** 300
>   - **Tokens Per Minute (TPM):** 1,000,000 (1M)

---

### Step 3- Add repositories

Once your Git account is connected successfully, Bito automatically detects your repositories and populates the `/usr/local/etc/bitoarch/.bitoarch-config.yaml` file with an initial list. Review this file to confirm which repositories you want to index — feel free to remove any that should be excluded or add others as needed. Once the list looks correct, save the file, and continue with the steps below.

> For versions older than 1.4.0, configuration file can be found in installation directory.

Below is an example of how the `.bitoarch-config.yaml` file is structured:

```yaml
repository:
  configured_repos:
    - namespace: your-org/repo-name-1
    - namespace: your-org/repo-name-2
    - namespace: your-org/repo-name-3
```

After updating the `.bitoarch-config.yaml` file, you have two options to proceed with adding your repositories for indexing:

1. **Auto Configure (recommended)**
    - Automatically saves the repositories and starts indexing
    - If needed, edit the repo list before selecting this option

2. **Manual Setup**
    - You have to manually update the configuration file and then start the indexing. Below we have provided complete details of the manual process.

Once you select an option, your **Bito MCP URL** and **Bito MCP Access Token** will be displayed. Make sure to store them in a safe place, you'll need them later when configuring MCP server in your AI coding agent (e.g., Claude Code, Cursor, Windsurf, GitHub Copilot (VS Code), etc.).

To manually apply the configuration, run this command:

```bash
bitoarch add-repos
```
---

### Step 4- Start indexing

Once your repositories are configured, AI Architect needs to analyze and index them to build the knowledge graph. This process scans your codebase structure, dependencies, and relationships to enable context-aware AI assistance.

Start the indexing process by running:

```bash
bitoarch index-repos
```

> The indexing process will take approximately 3-10 minutes per repository. Smaller repos take less time.

Once the indexing is complete, you can configure AI Architect MCP server in any coding or chat agent that supports MCP.

---

### Step 5- Check indexing status

Run this command to check the status of your indexing:

```bash
bitoarch index-status
```

**Example output:**

```
Configured Repositories

  Configured: 1
  Note: Config can change while an index session is running.

Index Status (Repo-level)

  State: ✓ success
  Progress: 1 / 1 completed

Index Status (Cross-Repo)

  State: ✓ success
```

**What each section represents:**

- **Configured Repositories:** Shows how many repositories are added in your config file for indexing.
- **Index Status (Repo-level):** Shows the indexing progress for each individual repository.
- **Index Status (Cross-Repo):** Shows the status of indexes that combine and process information across multiple repositories.
- **Overall Status:** Provides a single summary indicating whether indexing is still running, completed successfully, or failed.

---

### Step 6- Check MCP server details

To manually check the MCP server details (e.g. **Bito MCP URL** and **Bito MCP Access Token**), use the following command:

```bash
bitoarch mcp-info
```

If you need to update your **Bito MCP Access Token**, use the following command:

```bash
bitoarch rotate-mcp-token <new-token>
```

> Replace `<new-token>` with your new secure token value.
> **Important:** After rotating the token, you'll need to update it in all AI coding agents (Claude Code, Cursor, Windsurf, etc.) where you've configured this MCP server.

> You will need to ensure the AI Architect server is accessible over HTTPS if it is set up for team use.

---

<br />

<!-- Update repository list and re-index -->

## 4. Update repository list and re-index

You can update the repository list and re-index anytime after the initial setup through `.bitoarch-config.yaml` file.

Edit `/usr/local/etc/bitoarch/.bitoarch-config.yaml` file to add/remove repositories:

```bash
vim /usr/local/etc/bitoarch/.bitoarch-config.yaml
```

To apply the changes, run this command:

```bash
bitoarch update-repos
```

Start the re-indexing process using this command:

```bash
bitoarch index-repos
```

---

<br />

<!-- Setting up AI Architect MCP in coding agents -->

## 5. Setting up AI Architect MCP in coding agents

Now that AI Architect is installed and your repositories are indexed, the next step is to connect it to your AI coding tools (such as Claude Code, Cursor, Windsurf, GitHub Copilot, etc.) through the Model Context Protocol (MCP).

### Quick setup (recommended)
**Save time with our automated installer!** We provide a one-command setup that automatically configures AI Architect for all compatible AI coding tools on your system.

The automated installer will:

- Detect all supported AI tools installed on your system
- Configure them automatically with your MCP credentials
- Get you up and running in seconds instead of manually configuring each tool

👉 [Try our Quick MCP Integration Guide](https://docs.bito.ai/ai-architect/quick-mcp-integration-with-ai-coding-agents) for automated setup across all your tools.

### Manual setup
If you prefer hands-on control over your configuration or encounter issues with automated setup, we provide detailed step-by-step guides for each supported AI coding tool:

- [Guide for Claude Code](https://docs.bito.ai/ai-architect/guide-for-claude-code)
- [Guide for Claude Desktop](https://docs.bito.ai/ai-architect/guide-for-claude-desktop)
- [Guide for Claude.ai (Web)](https://docs.bito.ai/ai-architect/guide-for-claude.ai-web)
- [Guide for Cursor](https://docs.bito.ai/ai-architect/guide-for-cursor)
- [Guide for Windsurf](https://docs.bito.ai/ai-architect/guide-for-windsurf)
- [Guide for GitHub Copilot (VS Code)](https://docs.bito.ai/ai-architect/guide-for-github-copilot-vs-code)
- [Guide for Junie (JetBrains)](https://docs.bito.ai/ai-architect/guide-for-junie-jetbrains)
- [Guide for JetBrains AI Assistant](https://docs.bito.ai/ai-architect/guide-for-jetbrains-ai-assistant)
- [Guide for ChatGPT (Web & Desktop)](https://docs.bito.ai/ai-architect/guide-for-chatgpt-web-and-desktop)

---

<br />

<!-- SSO Authentication -->

## 6. SSO Authentication

AI Architect supports Single Sign-On (SSO) authentication for secure, multi-user access to the MCP server. SSO runs entirely on-prem — no authentication traffic leaves your environment except for identity provider federation (if Enterprise IdP is configured) and Bito API calls for SSO configurations.

### Authentication modes

AI Architect supports three authentication modes:

| Mode | Provider | How it works |
|------|----------|--------------|
| **Bearer Token** | None (SSO disabled) | Static MCP access token passed in the request header. This is the default mode. |
| **Bito Authentication** | Bito | OAuth flow validated via your Bito workspace. Ideal for teams already using Bito. |
| **Enterprise IdP** | Enterprise IdP | OAuth flow federated to your corporate SAML/OIDC identity provider (e.g., Okta, Azure AD, Google Workspace). |

> **Note:** If Enterprise IdP is selected but not yet configured, the system automatically falls back to Bito authentication until the IdP setup is complete.

---

### Setting up SSO during installation

SSO is configured during the setup process. When prompted with **"Configure SSO?"**, you can choose one of the following options:

1. **Enterprise IdP (SAML/OIDC)**
    - The setup process generates a configuration URL for your identity provider
    - Open the URL in your browser and configure your IdP (e.g., Okta, Azure AD, Google Workspace) with the provided details
    - Return to the setup and verify the connection

2. **Bito Authentication**
    - Enables OAuth authentication using your Bito workspace credentials
    - No additional IdP configuration is required

> **Note:** You can also configure or reconfigure SSO at any time after installation using the `bitoarch sso setup` command.

---

### Configuring SSO after installation

If you skipped SSO during initial setup or want to change your SSO configuration, you can use the following CLI commands:

**Set up or reconfigure SSO:**

```bash
bitoarch sso setup
```

This command will guide you through the SSO configuration process, including choosing between Enterprise IdP and Bito authentication.

**Check SSO status:**

```bash
bitoarch sso status
```

Displays the current SSO configuration and IdP connection status.

---

### Managing SSO

#### Enable SSO

Re-enable SSO after it has been temporarily disabled:

```bash
bitoarch sso enable
```

#### Disable SSO

You can disable SSO either temporarily or permanently:

```bash
bitoarch sso disable
```

You will be prompted to choose:
- **Temporary disable** — Turns off SSO authentication but preserves your IdP configuration. You can re-enable it later with `bitoarch sso enable`.
- **Permanent disable** — Removes the IdP configuration entirely and resets SSO settings. You will need to run `bitoarch sso setup` again to reconfigure.

#### Rotate SSO management key

Rotate the SSO tenant management key for security purposes:

```bash
bitoarch sso rotate-key
```

> **Important:** After rotating the key, SSO services will restart automatically. Active sessions may need to re-authenticate.

---

### SSO session configuration

SSO sessions are configurable with the following defaults:

| Setting | Default | Description |
|---------|---------|-------------|
| Session duration | 360 minutes (6 hours) | How long a session remains valid |
| Refresh token TTL | 300 minutes (5 hours) | How long a refresh token remains valid |
| Max concurrent sessions | 2 | Maximum number of concurrent sessions per user |

> **Note:** Session settings can be customized through environment variables in the `.env-bitoarch` configuration file.

---

<br />

<!-- Insights -->

## 7. Insights

AI Architect optionally enriches the knowledge graph with context from Jira, and Confluence giving coding agents deeper understanding of project activity, planned work, and documentation.

> **Note:** Insights is an optional feature. Repository indexing and MCP functionality work without it.

---

### Enabling and disabling features

Enable one or more insights sources during installation (when prompted) or at any time post-install:

```bash
bitoarch insights enable git
bitoarch insights enable ticket-tracker
bitoarch insights enable docs
```

Each `enable` command runs an interactive setup that collects the required credentials.

To disable a feature:

```bash
bitoarch insights disable git
bitoarch insights disable ticket-tracker
bitoarch insights disable docs
```

---

### Running insights

```bash
bitoarch insights run
bitoarch insights run --force              # Force a full refresh
```

---

### Checking status

```bash
bitoarch insights status
```

---

### Managing Jira project keys

```bash
bitoarch insights tracker-projects list
bitoarch insights tracker-projects add KEY1 KEY2
bitoarch insights tracker-projects remove KEY1
bitoarch insights discover-tracker-projects
```

---

### Updating credentials

```bash
bitoarch insights update-ticket-tracker
bitoarch insights update-doc-config
```

---

### Viewing configuration

```bash
bitoarch insights config
```

---

### Configuring lookback period

```bash
bitoarch insights set-lookback git 90
bitoarch insights set-lookback ticket-tracker 180
```

---

<br />

<!-- Plugins -->

## 8. Plugins

Plugins add optional capabilities — like answering questions in Slack or analyzing Jira tickets — on top of your self-hosted AI Architect installation. Each plugin is a self-contained service you install, configure, and remove with a single command. Installing, updating, or removing a plugin never affects the base platform, its databases, or your indexed repositories.

**Available plugins**

| Plugin | What it does | Integrates with |
|---|---|---|
| **Slack AI Assistant** (`ai-assistant`) | Ask AI Architect about your codebase, architecture, and repositories and get grounded answers directly in your Slack channels. | Slack |
| **Bito Task Analyzer** (`task-analyzer`) | Analyzes new and updated Jira tickets and posts its findings back as comments — either on every change or on `@bito` mention. | Jira |

Plugins are offered during installation once the base platform is healthy, and you can manage them any time with the `bitoarch plugin` commands:

```bash
# List available and installed plugins
bitoarch plugin list

# Install, configure, and check a plugin
bitoarch plugin install ai-assistant
bitoarch plugin config ai-assistant
bitoarch plugin status
```

Full setup, configuration, and troubleshooting steps for each plugin are in the [Plugins guide](https://github.com/gitbito/ai-architect/blob/main/docs/plugins.md).

---

<br />

<!-- Configuring AI Architect for Bito AI Code Review Agent -->

## 9. Configuring AI Architect for Bito AI Code Review Agent

Now that you have **AI Architect** set up, you can take your code quality to the next level by integrating it with **[Bito's AI Code Review Agent](https://bito.ai/product/ai-code-review-agent/)**. This powerful combination delivers significantly more accurate and context-aware code reviews by leveraging the deep codebase knowledge graph that AI Architect has built.

**Why integrate AI Architect with AI Code Review Agent?**

When the AI Code Review Agent has access to AI Architect's knowledge graph, it gains a comprehensive understanding of your entire codebase architecture — including microservices, modules, APIs, dependencies, and design patterns.

This enables the AI Code Review Agent to:

- **Provide system-aware code reviews** - Understand how changes in one service or module impact other parts of your system
- **Catch architectural inconsistencies** - Identify when new code doesn't align with your established patterns and conventions
- **Detect cross-repository issues** - Spot problems that span multiple repositories or services
- **Deliver more accurate suggestions** - Generate fixes that are grounded in your actual codebase structure and usage patterns
- **Reduce false positives** - Better understand context to avoid flagging valid code as problematic

### Getting started with AI Architect-powered code reviews

1. Log in to **[Bito Cloud](https://alpha.bito.ai/home/welcome)**
2. Open the **[AI Architect Settings](https://alpha.bito.ai/home/ai-architect/settings?mode=self-hosted)** dashboard.
3. In the **Server URL** field, enter your **Bito MCP URL**
4. In the **Auth token** field, enter your **Bito MCP Access Token**

**Need help getting started?** Contact our team at **[support@bito.ai](mailto:support@bito.ai)** to request a trial. We'll help you configure the integration and get your team up and running quickly.

---

<br />

<!-- Command reference -->

## 10. Command reference

Quick reference to CLI commands for managing Bito's AI Architect.

**Note:** After installation of AI Architect, the `bitoarch` command is available globally.

**Note:** For more details, refer to [Available commands](https://docs.bito.ai/ai-architect/available-commands).

### Lifecycle

| Command | Description |
|---------|-------|
| `bitoarch start` | For recovery if AI Architect services stopped/killed due to system issues |
| `bitoarch stop` | Stop all services (keeps data) |
| `bitoarch restart [--force]` | Restart services. `--force` reloads env and recreates containers |
| `bitoarch logs [service]` | Tail service logs (`-f`). All services if `service` omitted |
| `bitoarch update` | Refresh service images per `versions/service-versions.json` |
| `bitoarch upgrade [--version=<ver>]` | Upgrade platform (latest by default). Blue/green tarball swap; data preserved |
| `bitoarch reset` | Remove services, volumes, and config. Keeps install directory |
| `bitoarch uninstall` | Full removal (services + install directory) |

### Core operations

| Command | Description | Example |
|---------|-------------|---------|
| `bitoarch index-repos` | Trigger workspace repository indexing. Use `--only-new-repos` to index only newly added repositories | `bitoarch index-repos --only-new-repos` |
| `bitoarch index-status` | Check indexing status | View progress and state |
| `bitoarch pause-indexing` | Pause ongoing indexing process | `bitoarch pause-indexing` |
| `bitoarch resume-indexing` | Resume paused indexing process | `bitoarch resume-indexing` |
| `bitoarch stop-indexing` | Stop indexing completely | `bitoarch stop-indexing` |
| `bitoarch index-repo-list` | List all repositories | `bitoarch index-repo-list --status active` |
| `bitoarch show-config` | Show current configuration | `bitoarch show-config --raw` |

### Repository management

| Command | Description | Example |
|---------|-------------|---------|
| `bitoarch add-repo <namespace>` | Add single repository | `bitoarch add-repo myorg/myrepo` |
| `bitoarch remove-repo <namespace>` | Remove repository | `bitoarch remove-repo myorg/myrepo` |
| `bitoarch add-repos` | Load configuration from YAML | `bitoarch add-repos` |
| `bitoarch update-repos` | Update configuration from YAML | `bitoarch update-repos` |
| `bitoarch repo-info <name>` | Get detailed repository info | `bitoarch repo-info myrepo --dependencies` |
| `bitoarch fetch-repo-list` | Retrieve complete and incremental Git repository inventories | `bitoarch fetch-repo-list` |

### Service operations

| Command | Description | Example |
|---------|-------------|---------|
| `bitoarch status` | View all services status | Docker ps-like output |
| `bitoarch health` | Check health of all services | `bitoarch health --verbose` |

### Configuration

| Command | Description | Example |
|---------|-------------|---------|
| `bitoarch update-api-key` | Update Bito API key | Interactive or with --api-key flag |
| `bitoarch update-git-creds` | Update Git provider credentials | Interactive or with flags |
| `bitoarch update-llm-keys` | Update LLM API keys | Interactive prompt |
| `bitoarch rotate-mcp-token` | Rotate MCP access token | `bitoarch rotate-mcp-token <new-token>` |

### MCP operations

| Command | Description | Example |
|---------|-------------|---------|
| `bitoarch mcp-test` | Test MCP connection | Verify server connectivity |
| `bitoarch mcp-tools` | List available MCP tools | `bitoarch mcp-tools --details` |
| `bitoarch mcp-capabilities` | Show MCP server capabilities | `bitoarch mcp-capabilities --output caps.json` |
| `bitoarch mcp-info` | Show MCP configuration | Display URL and token info |
| `bitoarch mcp-tool-info <name>` | Show details for one MCP tool | `bitoarch mcp-tool-info search_code` |

### SSO management

| Command | Description | Example |
|---------|-------------|---------|
| `bitoarch sso setup` | Configure SSO (Enterprise IdP or Bito) | Interactive SSO setup wizard |
| `bitoarch sso status` | Check current SSO/IdP connection status | `bitoarch sso status` |
| `bitoarch sso enable` | Enable SSO authentication | `bitoarch sso enable` |
| `bitoarch sso disable` | Disable SSO (temporary or permanent) | `bitoarch sso disable` |
| `bitoarch sso rotate-key` | Rotate SSO tenant management key | `bitoarch sso rotate-key` |

### Insights

| Command | Description | Example |
|---------|-------------|---------|
| `bitoarch insights enable [feature]` | Enable an insights feature (`git`, `ticket-tracker`, or `docs`) | `bitoarch insights enable git` |
| `bitoarch insights disable [feature]` | Disable an insights feature | `bitoarch insights disable ticket-tracker` |
| `bitoarch insights run [--force]` | Run insights. `--force` forces a full refresh | `bitoarch insights run` |
| `bitoarch insights status` | Show insights progress | `bitoarch insights status` |
| `bitoarch insights config` | Show insights configuration | `bitoarch insights config` |
| `bitoarch insights set-lookback [feature] [days]` | Set lookback period for a feature | `bitoarch insights set-lookback git 90` |
| `bitoarch insights tracker-projects [action]` | Manage Jira project keys (`list`, `add`, `remove`, `set`) | `bitoarch insights tracker-projects add PROJ` |
| `bitoarch insights discover-tracker-projects` | List accessible Jira projects | `bitoarch insights discover-tracker-projects` |
| `bitoarch insights update-ticket-tracker` | Update ticket-tracker credentials | `bitoarch insights update-ticket-tracker` |
| `bitoarch insights update-doc-config` | Update Confluence credentials | `bitoarch insights update-doc-config` |

### Output options

Add these flags to any command:

| Flag | Purpose | Example |
|------|---------|---------|
| `--format json` | JSON output | For automation/scripts |
| `--raw` | Show full API response | For debugging |
| `--output json` | Filtered JSON output | For index-status |
| `--help` | Show command help | Get usage information |

### Getting help

| Command | Shows |
|---------|-------|
| `bitoarch --help` | Main menu with all commands |
| `bitoarch <command> --help` | Command-specific help |

### Version

Check CLI version:

```bash
bitoarch --version
```

---

<br />

<!-- Troubleshooting guide -->

## 11. Troubleshooting guide

```bash
# Check all services
bitoarch status
bitoarch health --verbose

# View full configuration
bitoarch show-config --raw

# Test MCP connection
bitoarch mcp-test

# Check indexing status with details
bitoarch index-status --raw

# Check setup log
tail -f setup.log

# Reset installation (removes all data and configuration)
bitoarch reset

# To stop all the service
bitoarch stop

# Restart service (for env based config updates)
bitoarch restart

# Force pull latest images and restart services
bitoarch update
```

### Logs & backups location

**Logs:**
- System installation: `/usr/local/var/bitoarch/logs/`
- User installation: `~/.local/bitoarch/var/logs/`

**Configuration backups:**
- System installation: `/usr/local/var/bitoarch/backups/configs/`
- User installation: `~/.local/bitoarch/var/backups/configs/`

---


## 12. Upgrading AI Architect


Upgrade your AI Architect installation to the latest version while preserving your data and configuration.
The upgrade process:
*   Automatically detects your current version
*   Downloads and extracts the new version
*   Migrates your configuration and data
*   Seamlessly transitions to the new version
*   Preserves all indexed repositories and settings

### Upgrade instructions

### Option 1: Upgrade from within your installation (Recommended)

[](#option-1-upgrade-from-within-your-installation-recommended)

If you're running **version 1.7.1 or higher**, run the following command to upgrade AI Architect to latest version:

```bash
bitoarch upgrade                    # latest
```

Or you can also upgrade to a specific version:

```bash
bitoarch upgrade --version=1.8.0    # specific version
```

* * *

### Option 2: Upgrade from external location


If you need to run the upgrade from outside your installation directory (useful for **version 1.0.0**), use the `--old-path` parameter:

```bash
# Download the upgrade script
curl -O https://github.com/gitbito/ai-architect/blob/main/upgrade.sh
chmod +x upgrade.sh

# Run upgrade with explicit path
./upgrade.sh --old-path=/path/to/bito-ai-architect --version=latest
```

* * *

### Upgrade parameters
The upgrade script supports the following parameters:

```bash
# Description
--version=VERSION

# Upgrade to specific version
--version=latest

# Upgrade from custom URL or file
--url=file:///path/to/package.tar.gz

# Specify installation path (required if running outside installation directory)
--old-path=/opt/bito-ai-architect

# Show help message
--help
```


>**Your data is safe:**
> All repositories, indexes, API keys, and settings are automatically preserved during upgrade.

* * *

### Deployment type compatibility

Upgrades must be performed within the same deployment type. You can only upgrade Docker to Docker or Kubernetes to Kubernetes.

To switch between deployment types (Docker to Kubernetes or Kubernetes to Docker), you must use the `bitoarch reset` command to remove all data and configuration, then perform a fresh installation with the desired deployment type.

```bash
bitoarch reset
curl -fsSL https://aiarchitect.bito.ai/install.sh | bash
```

> **Important:** Switching deployment types with `bitoarch reset` will result in data loss. All indexed repositories and configuration will be removed.

> **Note:** Kubernetes deployment support is available from version 1.3.0 onwards. Versions prior to 1.3.0 only support Docker deployment.

* * *

<!-- Support & contact -->

## 13. Support & contact

For comprehensive information and guidance on the AI Architect, including installation and configuration instructions, please refer to our detailed **[documentation available here](https://docs.bito.ai/ai-architect/overview)**. Should you require further assistance or have any inquiries, our support team is readily available to assist you.

Feel free to reach out to us via email at: **[support@bito.ai](mailto:support@bito.ai)**

<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->

[bito-shield]: https://img.shields.io/badge/Visit%20bito.ai-black.svg?style=for-the-badge&colorB=%232baaff
[bito-url]: https://bito.ai/
[contributors-shield]: https://img.shields.io/github/contributors/gitbito/ai-architect.svg?style=for-the-badge
[contributors-url]: https://github.com/gitbito/ai-architect/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/gitbito/ai-architect.svg?style=for-the-badge
[forks-url]: https://github.com/gitbito/ai-architect/network/members
[stars-shield]: https://img.shields.io/github/stars/gitbito/ai-architect.svg?style=for-the-badge
[stars-url]: https://github.com/gitbito/ai-architect/stargazers
[issues-shield]: https://img.shields.io/github/issues/gitbito/ai-architect.svg?style=for-the-badge
[issues-url]: https://github.com/gitbito/ai-architect/issues
[license-shield]: https://img.shields.io/badge/license-proprietary-red.svg?style=for-the-badge
[license-url]: https://github.com/gitbito/ai-architect/blob/main/LICENSE.md