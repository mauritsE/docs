---
title: "Mendix CLI Commands"
url: /refguide/mendix-cli-commands/
weight: 30
description: "Describes the commands and environment variables of the mendix command-line tool."
---

## Introduction

This page describes the commands of `mendix`, the command-line tool of [Mendix CLI](/refguide/mendix-cli/). You can run these commands yourself, for example in a terminal or a pipeline. Your AI agent uses Mendix CLI through its MCP server, which you start with the `run-mcp-server` command.

Mendix CLI reads and writes projects without Studio Pro or the [mx command-line tool](/refguide/mx-command-line-tool/).

The following commands show information about Mendix CLI:

* `mendix help` – lists the available commands
* `mendix COMMAND_NAME --help` – shows the options and exit codes of a command (replace `COMMAND_NAME` with the name of the command)
* `mendix --version` – shows the version of Mendix CLI

{{% alert color="warning" %}}
Make a copy of your project, or use version control, before you run a command that writes to the project, such as `convert` or `module-import`.
{{% /alert %}}

## Projects {#projects}

Most commands take a project. A project can be one of the following:

* An *.mpr* file
* A directory that contains exactly one *.mpr* file
* An app package (*.mpk*) – Mendix CLI unpacks the package once into a directory next to it, with the same name as the package. To unpack it into another directory, use the `--unpack-into` option.

## App Commands {#app}

The table below lists the commands that read, check, and change an app:

| Command | Description |
| --- | --- |
| `check` | Checks the app for issues. |
| `convert` | Converts a Mendix project. |
| `create-project` | Creates a new Mendix project. |
| `module-import` | Imports a module package into an *.mpr* file. |
| `show-version` | Shows the version of Studio Pro that was last used to edit the app. |
| `show-app-version` | Shows the application version of the app. |
| `set-app-version` | Sets the application version of the app. |
| `show-module-version` | Shows the version of a module. |
| `set-module-version` | Sets the version of a module. |
| `show-java-version` | Shows the Java version that is configured for the app. |
| `sync-java-dependencies` | Synchronizes managed Java dependencies. |
| `show-conversion-diagnostics` | Lists the conversion diagnostics that an upgrade or a save left open. |
| `resolve-conversion-diagnostics` | Resolves stored conversion diagnostics with a note. |
| `update-widgets` | Updates the widgets in a Mendix project to match the widget definitions in the *.mpk* files. |
| `rename-design-properties` | Updates renamed design properties. |
| `translate` | Exports and imports the translatable texts of an app. |
| `export-security-overview` | Exports the security overview. |
| `export-update-assistant` | Exports the deprecations for the Update Assistant. |
| `collect-native-deps` | Collects native dependencies. |

## Model File Commands {#model-files}

The table below lists the commands that work with *.mpr* files:

| Command | Description |
| --- | --- |
| `dump-mpr` | Exports a model as JSON data. |
| `analyze-mpr` | Analyzes the storage that an *.mpr* file uses. |
| `diff` | Compares *.mpr* files. |
| `merge` | Merges *.mpr* files. |

## Package Commands {#packages}

The table below lists the commands that export packages:

| Command | Description |
| --- | --- |
| `create-project-package` | Exports a project package. |
| `create-solution-package` | Exports a solution package. |
| `create-module-package` | Exports a module package. |

## Build and Run Commands {#build}

These commands need the build tools and Java 25. For more information, see the [Setting Up the Build Tools](/refguide/install-mendix-cli/#build-tools) section of *Install Mendix CLI*.

The table below lists the commands that build and run an app:

| Command | Description |
| --- | --- |
| `create-portable-package` | Builds a portable application package with MxBuild. |
| `run-app` | Builds the saved project and runs it locally until you stop it. |

## Build Tools Commands {#toolchain}

The table below lists the commands that manage the build tools (the toolchain) that Mendix CLI uses to build and run apps:

| Command | Description |
| --- | --- |
| `show-toolchain` | Shows the Studio Pro installation or toolchain that builds use. |
| `find-toolchain` | Finds an installed Studio Pro and saves it. |
| `set-toolchain` | Saves a Studio Pro installation or toolchain. |
| `download-toolchain` | Downloads MxBuild from the Mendix CDN. |

## Agent Commands {#agent}

The table below lists the commands for working with an AI agent:

| Command | Description |
| --- | --- |
| `run-mcp-server` | Starts an MCP server with the `read` and `apply` tools. |
| `export-skills` | Writes the skills that the MCP server uses to teach the agent into a directory. |
| `show-skill` | Shows one skill. |

For more information, see the [Connecting an Agent Manually](/refguide/install-mendix-cli/#connect-manually) section of *Install Mendix CLI*.

## Script Commands {#scripts}

Agents change a model by running Lisp scripts through the MCP server. You can also run Lisp scripts yourself, for example to test them or to use them in a pipeline.

The table below lists the commands for Lisp scripts:

| Command | Description |
| --- | --- |
| `run-lisp` | Runs a Lisp script against a project as one run. |
| `run-lisp-repl` | Opens a prompt in which every complete form is one run. |
| `check-lisp` | Reports every problem of Lisp scripts before they run. |
| `format-lisp` | Formats Lisp scripts in place. |

## Environment Variables {#environment-variables}

{{% todo %}}
Confirm these environment variables for 11.18. They come from the README of the 11.16 internal package and do not appear in `mendix help`.
{{% /todo %}}

The table below lists the environment variables that Mendix CLI reads:

| Variable | Description |
| --- | --- |
| `MENDIX_STUDIO_PRO_ROOT` | A Studio Pro installation folder to build and run apps with. Overrides the saved choice. |
| `MENDIX_TOOLCHAIN` | A build tools folder to build and run apps with. Overrides the saved choice. |
| `MENDIX_MCP_TOKEN` | The token that the MCP server accepts over HTTP, if you do not use the `--token` option. |
| `MENDIX_HOME` | The Mendix CLI home folder. The default is *~/.local/share/mendix-cli* on macOS and *%LOCALAPPDATA%\mendix-cli* on Windows. |
