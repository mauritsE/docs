---
title: "Install Mendix CLI"
url: /refguide/install-mendix-cli/
weight: 10
description: "Describes how to install Mendix CLI, connect it to your AI agent, and set up the build tools to build and run apps."
---

## Introduction

This how-to shows you how to do the following:

* Install Mendix CLI and connect it to your AI agent with the installer
* Connect an agent to Mendix CLI manually
* Use the `mendix` command in a terminal
* Set up the build tools to build and run apps
* Update and uninstall Mendix CLI

## Prerequisites

Before starting this how-to, make sure you have the following:

* A supported system and AI agent, as described in the [Requirements](/refguide/mendix-cli/#requirements) section of *Mendix CLI*
* A copy of your project, or your project on a version control branch, because the first save with Mendix CLI can upgrade the project to a newer Mendix version

## Installing Mendix CLI with the Installer {#install}

The Mendix CLI package contains an installer that sets up Mendix CLI for the AI agents on your computer.

{{% todo %}}
Add where to download the package for the public beta. Internal notes do not agree: "ships with Studio Pro", "a file in the Studio Pro installation folder and a public GitHub download", and "download location to be confirmed".
{{% /todo %}}

To install Mendix CLI, follow these steps:

1. Download the Mendix CLI package for your system.
2. Unpack the package.
3. Open a terminal in the unpacked folder and run the installer:

    * On macOS:

        ```shell
        ./install.sh
        ```

        If the shell says that the script is not executable, run `sh install.sh`.

    * On Windows, in PowerShell:

        ```powershell
        powershell -ExecutionPolicy Bypass -File install.ps1
        ```

    Without arguments, the installer sets up Mendix CLI for every supported agent that it finds. To choose the agents, add their names: `claude` (Claude Code), `codex` (Codex), `copilot` (GitHub Copilot CLI), `vscode` (GitHub Copilot in Visual Studio Code), and `pi` (Pi). For example, run `./install.sh claude vscode`.

4. Restart your agent. Visual Studio Code asks you to approve the local MCP server.

The installer copies Mendix CLI to *~/.local/share/mendix-cli* on macOS, or *%LOCALAPPDATA%\mendix-cli* on Windows, and adds a small plugin for each agent. After the installation, you can delete the unpacked folder.

To check the installation in Claude Code, run `/mcp`. The list shows a `mendix` server as connected. If the server is missing, restart Claude Code. If it is still missing, run the installer again.

## Connecting an Agent Manually {#connect-manually}

If the installer does not set up your agent, or if you want to configure the agent yourself, connect the agent to the MCP server of Mendix CLI in one of the following ways:

* The agent starts Mendix CLI itself and talks to it over standard input and output. This is the simplest option.
* You start the MCP server yourself, and the agent connects to it over HTTP.

### Letting the Agent Start Mendix CLI {#stdio}

Configure the agent to run the following command, where `<App.mpr>` is your project file:

```shell
mendix run-mcp-server <App.mpr>
```

If you leave out the project, the model is empty and the agent opens a project with its first script.

### Starting the MCP Server over HTTP {#http}

To start the MCP server yourself, run the following command:

```shell
mendix run-mcp-server <App.mpr> --http
```

The server listens at `http://127.0.0.1:7337/mcp` with Streamable HTTP. It accepts connections from your own computer only, and from one agent at a time. To use another port, add `--port <number>`. To let the server pick a free port, use `--port 0`.

Every request must send the header `Authorization: Bearer <token>`. The server takes the token from the first of these that is set:

1. The `--token` option
2. The `MENDIX_MCP_TOKEN` environment variable
3. A new token that the server writes to the file *mcp-token* in the Mendix CLI home folder, which only you can read

The Mendix CLI home folder is the `MENDIX_HOME` environment variable, or *~/.local/share/mendix-cli* on macOS and *%LOCALAPPDATA%\mendix-cli* on Windows. The server never prints the token.

### Agent Configuration Examples {#agent-config}

In the examples below, replace `<folder>` with the folder that contains the `mendix` executable, `<App.mpr>` with your project, and `<token>` with the token of the server.

{{% todo %}}
Confirm the path of the `mendix` executable after installation in the public beta. In the 11.16 internal package, it was *~/.local/share/mendix-cli/runtime/osx-arm64/mendix* on macOS.
{{% /todo %}}

**Claude Code**:

```shell
claude mcp add mendix -- <folder>/mendix run-mcp-server <App.mpr>
```

For a server that is already running:

```shell
claude mcp add --transport http mendix http://127.0.0.1:7337/mcp --header "Authorization: Bearer <token>"
```

**Codex**, in *~/.codex/config.toml*:

```toml
[mcp_servers.mendix]
command = "<folder>/mendix"
args = ["run-mcp-server", "<App.mpr>"]
```

For a server that is already running, with the token in the `MENDIX_MCP_TOKEN` environment variable:

```toml
[mcp_servers.mendix]
url = "http://127.0.0.1:7337/mcp"
bearer_token_env_var = "MENDIX_MCP_TOKEN"
```

**GitHub Copilot CLI**, in *~/.copilot/mcp-config.json*:

```json
{ "mcpServers": { "mendix": { "type": "stdio", "command": "<folder>/mendix", "args": ["run-mcp-server", "<App.mpr>"], "tools": ["*"] } } }
```

For a server that is already running, use this as the `mendix` entry:

```json
{ "type": "http", "url": "http://127.0.0.1:7337/mcp", "headers": { "Authorization": "Bearer <token>" }, "tools": ["*"] }
```

**GitHub Copilot in Visual Studio Code**, in the *.vscode/mcp.json* file of the workspace or in your user *mcp.json* file:

```json
{ "servers": { "mendix": { "type": "stdio", "command": "<folder>/mendix", "args": ["run-mcp-server", "<App.mpr>"] } } }
```

For a server that is already running, use this as the `mendix` entry:

```json
{ "type": "http", "url": "http://127.0.0.1:7337/mcp", "headers": { "Authorization": "Bearer <token>" } }
```

**Other MCP clients** start `<folder>/mendix run-mcp-server <App.mpr>` and use newline-delimited JSON-RPC over standard input and output. Alternatively, they connect to the server URL with Streamable HTTP and the header `Authorization: Bearer <token>`.

### Adding the Entry Skill {#skills}

The MCP server provides the skills that teach the agent how to work with Mendix. The agent needs only the entry skill, which tells it to ask the server for the other skills. The installer adds the entry skill for you. When you connect an agent manually, add it yourself:

1. Write the entry skill to a folder:

    ```shell
    mendix export-skills <folder> --stub
    ```

    Without `--stub`, the command writes every skill in full.

2. Put the folder where your agent reads skills, such as *~/.claude/skills* for Claude Code or *~/.copilot/skills* for GitHub Copilot.

## Using the Command Line {#path}

The installer does not add `mendix` to your `PATH`. To run `mendix` from any folder, add the folder that contains the executable to your `PATH`. For example, on macOS with zsh:

```shell
echo 'export PATH="$HOME/.local/share/mendix-cli/runtime/osx-arm64:$PATH"' >> ~/.zshrc
```

On Windows, in PowerShell:

```powershell
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "User") + ";$env:LOCALAPPDATA\mendix-cli\runtime\win-x64", "User")
```

To check the result, open a new terminal and run `mendix --version`. It prints the version of Mendix CLI and the Mendix version that it reads and writes. The first start of `mendix` takes a few seconds. Later starts are faster.

## Setting Up the Build Tools {#build-tools}

Reading, checking, changing, and saving a model work without build tools. To build and run apps, Mendix CLI uses the build tools of an installed Studio Pro, or MxBuild, of the same Mendix version as the engine. It also needs Java 25 on the `PATH`.

The first time you build or run an app, Mendix CLI looks for an installed Studio Pro of the right version, tells you which one it found, and saves that choice. Later builds use the saved choice.

* On macOS, install Studio Pro of the right version. No build tools are available to download for macOS.
* On Windows and Linux, you can download MxBuild instead, if Studio Pro is not installed.

The following environment variables override the saved choice:

* `MENDIX_STUDIO_PRO_ROOT` – a Studio Pro installation folder
* `MENDIX_TOOLCHAIN` – a build tools folder

For the commands that show, find, and download the build tools, see [Mendix CLI Commands](/refguide/mendix-cli-commands/#toolchain).

## Updating and Uninstalling Mendix CLI {#update}

To update Mendix CLI, run the installer of the newer package. It replaces the earlier version and keeps your saved build tools choice.

To uninstall Mendix CLI, remove it from each agent, then delete the Mendix CLI home folder (*~/.local/share/mendix-cli* or *%LOCALAPPDATA%\mendix-cli*):

* Claude Code – run `claude plugin uninstall mendix@mendix-cli` and `claude plugin marketplace remove mendix-cli`.
* Codex – delete the `[plugins."mendix@mendix-cli"]` section from *~/.codex/config.toml* and remove the Mendix CLI marketplace.
* GitHub Copilot CLI and Visual Studio Code – delete the `mendix` entry from *~/.copilot/mcp-config.json* and the *mendix* folder from *~/.copilot/skills*.
* Pi – run `pi remove ~/.local/share/mendix-cli/pi/mendix-cli`.

{{% todo %}}
Confirm the name of the Codex marketplace to remove. The 11.16 internal README calls it `ham`.
{{% /todo %}}
