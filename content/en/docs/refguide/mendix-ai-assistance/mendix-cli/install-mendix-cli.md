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
* A copy of your project, or your project on a version control branch (the first save with Mendix CLI upgrades a project of an older version to Mendix 11.18)

## Installing Mendix CLI with the Installer {#install}

Mendix CLI comes with Studio Pro 11.18 and above. The Mendix CLI package contains an installer. The installer sets up Mendix CLI for the AI agents on your computer.

{{% todo %}}
Add where the Mendix CLI package is in the Studio Pro installation, and whether it must be unpacked before you run the installer.
{{% /todo %}}

To install Mendix CLI, follow these steps:

1. Go to the Mendix CLI package in your Studio Pro installation.
2. Unpack the package.
3. Open a terminal in the unpacked folder and run the installer:

    * On macOS:

        ```shell
        ./install.sh
        ```

        If the shell says that the script is not executable, run `sh install.sh`.

    * On Windows, run the following command in PowerShell:

        ```powershell
        powershell -ExecutionPolicy Bypass -File install.ps1
        ```

    Without arguments, the installer sets up Mendix CLI for every supported agent that it finds. To choose the agents, add their names: `claude` (Claude Code), `codex` (Codex), `copilot` (GitHub Copilot CLI), `vscode` (GitHub Copilot in Visual Studio Code), and `pi` (Pi). For example, `./install.sh claude vscode` sets up Claude Code and Visual Studio Code.

4. Restart your agent. If you use Visual Studio Code, approve the local MCP server when Visual Studio Code asks you to.

The installer copies Mendix CLI to *~/.local/share/mendix-cli* on macOS or *%LOCALAPPDATA%\mendix-cli* on Windows, and adds a small plugin for each agent. After the installation, you can delete the unpacked folder.

To check the installation in Claude Code, run `/mcp`. The list shows a `mendix` server as connected. If the server is missing, restart Claude Code. If it is still missing, run the installer again.

## Connecting an Agent Manually {#connect-manually}

If the installer does not set up your agent, or if you want to configure the agent yourself, connect the agent to the MCP server of Mendix CLI in one of the following ways:

* [Standard input and output](#stdio) – The agent starts Mendix CLI itself and communicates with it over standard input and output. This is the simplest option.
* [HTTP](#http) – You start the MCP server yourself, and the agent connects to it over HTTP.

### Letting the Agent Start Mendix CLI {#stdio}

Configure the agent to run the following command. Replace `PROJECT_FILE` with the path to the *.mpr* file of your project.

```shell
mendix run-mcp-server PROJECT_FILE
```

If you leave out the project file, the model is empty, and the agent opens a project with its first script.

### Starting the MCP Server over HTTP {#http}

To start the MCP server yourself, run the following command. Replace `PROJECT_FILE` with the path to the *.mpr* file of your project.

```shell
mendix run-mcp-server PROJECT_FILE --http
```

The server uses Streamable HTTP at `http://127.0.0.1:7337/mcp`. It accepts connections only from your own computer, and from one agent at a time. To use another port, add the `--port` option with the port number. To let the server choose a free port, use `--port 0`. For all options, see the [run-mcp-server](/refguide/mendix-cli-commands/#run-mcp-server) section of *Mendix CLI Commands*.

Every request must send the header `Authorization: Bearer TOKEN`, where `TOKEN` is the token of the server. The server uses the first of the following tokens that is set:

1. The `--token` option
2. The `MENDIX_MCP_TOKEN` environment variable
3. A new token that the server writes to the *mcp-token* file in the Mendix CLI home folder (only you can read this file)

The Mendix CLI home folder is the `MENDIX_HOME` environment variable, or *~/.local/share/mendix-cli* on macOS and *%LOCALAPPDATA%\mendix-cli* on Windows. The server never prints the token.

### Agent Configuration Examples {#agent-config}

The examples below show how to configure common agents. In each example, replace the following placeholders:

* `MENDIX_CLI_FOLDER` – the folder that contains the `mendix` executable
* `PROJECT_FILE` – the path to the *.mpr* file of your project
* `TOKEN` – the token of the server

{{% todo %}}
Confirm the path of the `mendix` executable after installation in the public beta. In the 11.16 internal package, it was *~/.local/share/mendix-cli/runtime/osx-arm64/mendix* on macOS.
{{% /todo %}}

#### Claude Code

To let Claude Code start Mendix CLI, run the following command:

```shell
claude mcp add mendix -- MENDIX_CLI_FOLDER/mendix run-mcp-server PROJECT_FILE
```

To connect Claude Code to a server that is already running, run the following command:

```shell
claude mcp add --transport http mendix http://127.0.0.1:7337/mcp --header "Authorization: Bearer TOKEN"
```

#### Codex

To let Codex start Mendix CLI, add the following to *~/.codex/config.toml*:

```toml
[mcp_servers.mendix]
command = "MENDIX_CLI_FOLDER/mendix"
args = ["run-mcp-server", "PROJECT_FILE"]
```

To connect Codex to a server that is already running, set the `MENDIX_MCP_TOKEN` environment variable to the token and add the following to *~/.codex/config.toml*:

```toml
[mcp_servers.mendix]
url = "http://127.0.0.1:7337/mcp"
bearer_token_env_var = "MENDIX_MCP_TOKEN"
```

#### GitHub Copilot CLI

To let GitHub Copilot CLI start Mendix CLI, add the following to *~/.copilot/mcp-config.json*:

```json
{ "mcpServers": { "mendix": { "type": "stdio", "command": "MENDIX_CLI_FOLDER/mendix", "args": ["run-mcp-server", "PROJECT_FILE"], "tools": ["*"] } } }
```

To connect GitHub Copilot CLI to a server that is already running, use the following as the `mendix` entry:

```json
{ "type": "http", "url": "http://127.0.0.1:7337/mcp", "headers": { "Authorization": "Bearer TOKEN" }, "tools": ["*"] }
```

#### GitHub Copilot in Visual Studio Code

To let Visual Studio Code start Mendix CLI, add the following to the *.vscode/mcp.json* file of the workspace or to your user *mcp.json* file:

```json
{ "servers": { "mendix": { "type": "stdio", "command": "MENDIX_CLI_FOLDER/mendix", "args": ["run-mcp-server", "PROJECT_FILE"] } } }
```

To connect Visual Studio Code to a server that is already running, use the following as the `mendix` entry:

```json
{ "type": "http", "url": "http://127.0.0.1:7337/mcp", "headers": { "Authorization": "Bearer TOKEN" } }
```

#### Other MCP Clients

An MCP client can start `MENDIX_CLI_FOLDER/mendix run-mcp-server PROJECT_FILE` and use newline-delimited JSON-RPC over standard input and output. It can also connect to the server URL with Streamable HTTP and the header `Authorization: Bearer TOKEN`.

### Adding the Entry Skill {#skills}

The MCP server provides the skills that teach the agent how to work with Mendix. The agent needs only the entry skill, which tells it to ask the server for the other skills. The installer adds the entry skill for you. When you connect an agent manually, add the entry skill yourself.

To add the entry skill, follow these steps:

1. Write the entry skill to a folder. Replace `SKILLS_FOLDER` with the folder.

    ```shell
    mendix export-skills SKILLS_FOLDER --stub
    ```

    Without `--stub`, the command writes every skill in full.

2. Put the folder where your agent reads skills, such as *~/.claude/skills* for Claude Code or *~/.copilot/skills* for GitHub Copilot.

## Using the Command Line {#path}

The installer does not add `mendix` to your `PATH`. To run `mendix` from any folder, add the folder that contains the executable to your `PATH`. For example, on macOS with zsh, run the following command:

```shell
echo 'export PATH="$HOME/.local/share/mendix-cli/runtime/osx-arm64:$PATH"' >> ~/.zshrc
```

On Windows, run the following command in PowerShell:

```powershell
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "User") + ";$env:LOCALAPPDATA\mendix-cli\runtime\win-x64", "User")
```

To check the result, open a new terminal and run `mendix --version`. The command shows the version of Mendix CLI. The first start of `mendix` takes a few seconds. Later starts are faster.

## Setting Up the Build Tools {#build-tools}

You can read, check, change, and save a model without build tools. To build and run apps, Mendix CLI uses the build tools of an installed Studio Pro 11.18, or MxBuild 11.18. It also needs Java 25 on the `PATH`.

The first time you build or run an app, Mendix CLI looks for an installed Studio Pro of the right version, tells you which one it found, and saves that choice. Later builds use the saved choice.

How you get the build tools depends on your system:

* macOS – Install Studio Pro of the right version. MxBuild is not available for download for macOS.
* Windows – Install Studio Pro of the right version, or download MxBuild with `mendix download-toolchain`.

{{% todo %}}
Confirm that `download-toolchain` does not work on macOS. Internal notes say MxBuild is not on the Mendix CDN for macOS; the `--help` output does not say so.
{{% /todo %}}

The following environment variables override the saved choice:

* `MENDIX_STUDIO_PRO_ROOT` – a Studio Pro installation folder
* `MENDIX_TOOLCHAIN` – a build tools folder

For the commands that show, find, and download the build tools, see [Mendix CLI Commands](/refguide/mendix-cli-commands/#toolchain).

## Updating and Uninstalling Mendix CLI {#update}

To update Mendix CLI, run the installer of the newer package. It replaces the earlier version and keeps your saved build tools choice.

To uninstall Mendix CLI, remove it from each agent, and then delete the Mendix CLI home folder (*~/.local/share/mendix-cli* or *%LOCALAPPDATA%\mendix-cli*). The list below shows how to remove Mendix CLI from each agent:

* Claude Code – run `claude plugin uninstall mendix@mendix-cli` and `claude plugin marketplace remove mendix-cli`.
* Codex – delete the `[plugins."mendix@mendix-cli"]` section from *~/.codex/config.toml* and remove the Mendix CLI marketplace.
* GitHub Copilot CLI and Visual Studio Code – delete the `mendix` entry from *~/.copilot/mcp-config.json* and the *mendix* folder from *~/.copilot/skills*.
* Pi – run `pi remove ~/.local/share/mendix-cli/pi/mendix-cli`.

{{% todo %}}
Confirm the name of the Codex marketplace to remove.
{{% /todo %}}
