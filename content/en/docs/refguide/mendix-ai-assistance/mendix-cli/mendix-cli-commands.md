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
| [`convert`](#convert) | Converts a Mendix project. |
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
| [`download-toolchain`](#download-toolchain) | Downloads MxBuild from the Mendix CDN. |

## Agent Commands {#agent}

The table below lists the commands for working with an AI agent:

| Command | Description |
| --- | --- |
| [`run-mcp-server`](#run-mcp-server) | Starts an MCP server with the `read` and `apply` tools. |
| [`export-skills`](#export-skills) | Writes the skills that the MCP server uses to teach the agent into a directory. |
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

## Command Details {#details}

This section describes the options of some commands. For the options of the other commands, run `mendix COMMAND_NAME --help`.

### run-mcp-server {#run-mcp-server}

The `run-mcp-server` command starts an MCP server with the `read` and `apply` tools. By default, the server uses standard input and output (newline-delimited JSON-RPC). Without a project, the model is empty, and a script opens a project with `(load-project "path")`.

```shell
mendix run-mcp-server [MPR_FILE] [OPTIONS]
```

The table below lists the options of `run-mcp-server`:

| Option | Description |
| --- | --- |
| `--http` | Serves Streamable HTTP at `http://127.0.0.1:PORT/mcp` instead of standard input and output. |
| `--port PORT` | The port to listen on. The default is `7337`. Use `0` to take a free port. |
| `--token TOKEN` | The token that every HTTP request must send. If you do not set it, the server uses `MENDIX_MCP_TOKEN`. If that is not set either, the server creates a new token and writes it to the *mcp-token* file in `MENDIX_HOME`, which only you can read. The server never prints the token. |
| `--cache DIRECTORY` | Opens the project through the persistent cache in the given directory, instead of the cache of the project. |
| `--no-cache` | Opens the project without a cache. Anything that the run keeps, such as the conversion diagnostics of an upgrade, is discarded with it. |
| `--timing` | Prints the time of each phase to standard error, in milliseconds. |
| `--heap-limit MB` | The maximum size of the managed heap after a garbage collection. Above this limit, the loaded units, the query results, and the unwritten cache records release memory, cheapest first. |
| `--cache-memory-budget MB` | The maximum memory that the loaded units, the query results, and the unwritten cache records can hold together, by their own estimates. Above this limit, they release memory, cheapest first. |
| `--unpack-into DIRECTORY` | Unpacks an app package into the given directory, instead of the directory next to it. |
| `--force-newer` | Opens a project that a newer Mendix version saved, read-only. Without this option, Mendix CLI refuses the project, as Studio Pro does. |
| `--enable-security-recommendations` | Also reports the security recommendations CI8587 to CI8590, which are off by default. |

### export-skills {#export-skills}

The `export-skills` command writes every skill to *DIRECTORY/SKILL_NAME/SKILL.md*, in the Agent Skills format.

```shell
mendix export-skills DIRECTORY [OPTIONS]
```

The table below lists the options of `export-skills`:

| Option | Description |
| --- | --- |
| `--stub` | Writes only the stub of the base skill. The stub is the entry point for the agent plugins, and loads the full text from the MCP server. |
| `-n`, `--dry-run` | Writes nothing. Exits with `1` when a file differs. |

### convert {#convert}

The `convert` command converts app packages or an app directory to the Mendix version of Mendix CLI. When it converts in place, it first backs up the project in the *.mendix-cache/cli/upgrade* folder, and keeps the storage format of the project.

```shell
mendix convert INPUT... OUTPUT [OPTIONS]
```

The table below lists the options of `convert`:

| Option | Description |
| --- | --- |
| `-p`, `--in-place` | Converts an app directory in place. |
| `-s`, `--skip-error-check` | Skips the check for errors. |
| `-n`, `--dry-run` | Shows only the plan. The project opens read-only, and nothing is written. Use it with `-p`. |
| `-j`, `--json FILE` | Also writes the plan as JSON. With `-`, writes the JSON to standard output instead of the text. Use it with `-p` and `--dry-run`. |
| `--record DIRECTORY` | Also writes the conversion log, as *conversion-log.txt*, to the given directory. Use it with `-p`. |
| `--cache DIRECTORY` | Opens the project through the persistent cache in the given directory, instead of the cache of the project. |
| `--no-cache` | Opens the project without a cache. Anything that the run keeps, such as the conversion diagnostics of an upgrade, is discarded with it. |
| `--timing` | Prints the time of each phase to standard error, in milliseconds. |
| `--heap-limit MB` | The maximum size of the managed heap after a garbage collection. |
| `--cache-memory-budget MB` | The maximum memory that the loaded units, the query results, and the unwritten cache records can hold together. |
| `--unpack-into DIRECTORY` | Unpacks an app package into the given directory, instead of the directory next to it. |

The table below lists the exit codes of `convert`:

| Exit Code | Meaning |
| --- | --- |
| `0` | The command succeeded. |
| `1` | An internal error occurred. |
| `2` | The command-line options are wrong. |
| `3` | The conversion failed. |

### download-toolchain {#download-toolchain}

The `download-toolchain` command downloads MxBuild from the Mendix CDN into `MENDIX_HOME`, checks its SHA-256 checksum, and saves it as the toolchain. By default, it downloads the Mendix version that Mendix CLI writes.

```shell
mendix download-toolchain [MENDIX_VERSION]
```

## Exit Codes {#exit-codes}

The `run-mcp-server`, `export-skills`, and `download-toolchain` commands use the following exit codes. Other commands can use different exit codes, as `convert` does. To see the exit codes of a command, run `mendix COMMAND_NAME --help`.

| Exit Code | Meaning |
| --- | --- |
| `0` | The command succeeded. |
| `1` | A file differs (`export-skills` with `--dry-run` only). |
| `100` | The arguments are wrong. |
| `111` | The project file is not found. |
| `200` | An output cannot be written. |
| `300` | The command failed, because of a script error, a refusal, or a failed build. |
| `400` | Mendix CLI cannot open the project, because of its Mendix version. |

## Environment Variables {#environment-variables}

{{% todo %}}
Confirm `MENDIX_STUDIO_PRO_ROOT` and `MENDIX_TOOLCHAIN` for 11.18. They come from the README of the 11.16 internal package and do not appear in the help output.
{{% /todo %}}

The table below lists the environment variables that Mendix CLI reads:

| Variable | Description |
| --- | --- |
| `MENDIX_STUDIO_PRO_ROOT` | A Studio Pro installation folder to build and run apps with. Overrides the saved choice. |
| `MENDIX_TOOLCHAIN` | A build tools folder to build and run apps with. Overrides the saved choice. |
| `MENDIX_MCP_TOKEN` | The token that the MCP server accepts over HTTP, if you do not use the `--token` option. |
| `MENDIX_HOME` | The Mendix CLI home folder. The default is *~/.local/share/mendix-cli* on macOS and *%LOCALAPPDATA%\mendix-cli* on Windows. |
