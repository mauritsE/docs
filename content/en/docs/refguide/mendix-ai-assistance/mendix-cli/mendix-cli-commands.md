---
title: "Mendix CLI Commands"
url: /refguide/mendix-cli-commands/
weight: 30
description: "Describes the commands and environment variables of the mendix command-line tool."
---

{{% todo %}}
Verify every command and option on this page against the output of `mendix help` and `mendix help <command>` of the public beta build, and add the commands that are missing. This draft lists only the commands that appear in the internal Mendix CLI guides of November 2026.
{{% /todo %}}

## Introduction

This page describes the commands of `mendix`, the command-line tool of [Mendix CLI](/refguide/mendix-cli/). You can run these commands yourself, for example in a terminal or a pipeline. Your AI agent uses Mendix CLI through its MCP server, which you start with the `run-mcp-server` command.

To list the commands, run `mendix help`. To see the options of a command, run `mendix help COMMAND_NAME`, where `COMMAND_NAME` is the name of the command.

{{% alert color="warning" %}}
Make a copy of your project, or use version control, before you run a command that writes to the project, such as `convert` or `module-import`.
{{% /alert %}}

## General Options {#general}

The table below lists options that work with every command:

| Option | Description |
| --- | --- |
| `--version` | Shows the version of Mendix CLI and the Mendix version that it reads and writes. With `--metamodel`, shows the build of that engine. |
| `--metamodel MENDIX_VERSION` | Runs the command in the engine of the given Mendix version, for example `mendix --metamodel 11.16 check App.mpr`. |

## Model Commands {#model}

The table below lists the commands that work with a project:

| Command | Description | Example |
| --- | --- | --- |
| `check` | Checks the project for errors and warnings, with the codes and messages of Studio Pro. | `mendix check App.mpr` |
| `convert` | Upgrades the project to the Mendix version of the engine. With `--dry-run`, shows the upgrade plan without writing anything. | `mendix convert -p App.mpr --dry-run` |
| `module-import` | Imports a module package (*.mpk*) into the project. | |
| `metamodels` | Lists the engines in the package, one for each Mendix version that Mendix CLI supports. | `mendix metamodels` |

{{% todo %}}
Add the options and exit codes of `check` (the experimental release scope mentions mx-compatible exit codes, an option for the codes of Mendix CLI itself, SARIF output, and `--fail-on`) and the syntax of `module-import`. Confirm whether `create-project` and `export-security-overview` are in the public beta.
{{% /todo %}}

## Build and Run Commands {#build}

These commands need the build tools and Java 25. For more information, see the [Setting Up the Build Tools](/refguide/install-mendix-cli/#build-tools) section of *Install Mendix CLI*.

The table below lists the commands that build and run an app:

| Command | Description | Example |
| --- | --- | --- |
| `create-portable-package` | Builds a portable package of the app. | `mendix create-portable-package App.mpr -o app.zip` |
| `run-app` | Builds and runs the app locally. | `mendix run-app App.mpr` |

## Build Tools Commands {#toolchain}

These commands show, find, and download the build tools that Mendix CLI uses to build and run apps.

{{% todo %}}
Confirm the syntax. The 11.16 internal package uses `show-toolchain`, `find-toolchain`, `set-toolchain <path>`, and `download-toolchain`. The onboarding guide for the build of 2026-11-25 uses `toolchain list`, `toolchain find`, and `toolchain download <version>`.
{{% /todo %}}

The table below lists the build tools commands, as described for the build of 2026-11-25:

| Command | Description |
| --- | --- |
| `toolchain list` | Shows which Studio Pro or MxBuild builds and runs your apps for each Mendix version. |
| `toolchain find` | Looks for installed Studio Pro versions and saves the newest one for each Mendix version. Run it after you install another Studio Pro version. |
| `toolchain download MENDIX_VERSION` | Downloads MxBuild of the given Mendix version. This command is available on Windows only. |

## Agent Commands {#agent}

The table below lists the commands for working with an AI agent:

| Command | Description | Example |
| --- | --- | --- |
| `run-mcp-server` | Starts the MCP server for an agent. Without `--http`, the server uses standard input and output. With `--http`, it serves Streamable HTTP. Options: `--port PORT`, `--token TOKEN`. | `mendix run-mcp-server App.mpr --http` |
| `export-skills` | Writes the skills of Mendix CLI to a folder. With `--stub`, writes only the entry skill. | `mendix export-skills ./skills --stub` |

For more information, see the [Connecting an Agent Manually](/refguide/install-mendix-cli/#connect-manually) section of *Install Mendix CLI*.

## Script Commands {#scripts}

Agents change a model by running scripts through the MCP server. You can also run scripts yourself, for example to test them or to use them in a pipeline.

{{% todo %}}
Confirm the names and options of the script commands in the public beta. The 11.16 internal package has `run-lisp-repl <project.mpr>`, an interactive prompt. The experimental release scope also lists `run-lisp`, `check-lisp`, and `format-lisp`. The onboarding guide of the 2026-11-25 build calls the script language Scheme.
{{% /todo %}}

## Environment Variables {#environment-variables}

The table below lists the environment variables that Mendix CLI reads:

| Variable | Description |
| --- | --- |
| `MENDIX_METAMODEL` | The Mendix version of the engine to use, for example `11.16`. |
| `MENDIX_STUDIO_PRO_ROOT` | A Studio Pro installation folder to build and run apps with. Overrides the saved choice. |
| `MENDIX_TOOLCHAIN` | A build tools folder to build and run apps with. Overrides the saved choice. |
| `MENDIX_MCP_TOKEN` | The token that the MCP server accepts over HTTP, if you do not use the `--token` option. |
| `MENDIX_HOME` | The Mendix CLI home folder. The default is *~/.local/share/mendix-cli* on macOS and *%LOCALAPPDATA%\mendix-cli* on Windows. |
