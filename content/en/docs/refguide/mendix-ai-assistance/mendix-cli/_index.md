---
title: "Mendix CLI"
url: /refguide/mendix-cli/
weight: 7
description: "Describes Mendix CLI, the command-line tool that lets you and your AI agent read, check, change, build, and run a Mendix app without Studio Pro."
---

{{% alert color="warning" %}}
Mendix CLI is in Public Beta. For more information, see [Release Status](/releasenotes/release-status/).
{{% /alert %}}

{{% todo %}}
Confirm the Studio Pro version that the public beta ships with (11.18 per internal planning) and the final product name ("Mendix CLI" or "MXCLI").
{{% /todo %}}

## Introduction

Mendix CLI is a command-line tool that reads, checks, changes, builds, and runs Mendix apps. Its command is `mendix`. It works directly on the app's project file (*.mpr*) or on an app package (*.mpk*), so Studio Pro does not have to be installed or running to read and change a model.

Mendix CLI is built for agentic development. An AI agent, such as Claude Code, Codex, or GitHub Copilot, connects to Mendix CLI through its [Model Context Protocol (MCP)](https://modelcontextprotocol.io/introduction) server. You ask the agent in plain language, and the agent uses Mendix CLI to answer questions about the model, check it for errors, change it, and build and run the app. You can also use the `mendix` command yourself, for example in a terminal or a pipeline.

{{% alert color="info" %}}
Mendix CLI is a different tool from the [mx command-line tool](/refguide/mx-command-line-tool/) that comes with Studio Pro, and from `mxcli`, the open-source tool from Mendix Labs.
{{% /alert %}}

## Mendix CLI, Maia, and the Studio Pro MCP Server {#compare}

Mendix offers several ways to use an agent with your app. The table below shows how they differ:

| Option | Where the Agent Works | Requires Studio Pro |
| --- | --- | --- |
| [Maia](/refguide/maia-make/) | In Studio Pro, as the built-in agent. | Yes |
| [Studio Pro MCP Server](/refguide/studio-pro-mcp-server/) | In your own agent, which uses Maia capabilities through Studio Pro. Studio Pro shows the changes in real time. | Yes, running with the app open |
| Mendix CLI | In your own agent, which works directly on the project files. | Only to build and run apps on macOS |

For more information on how these options fit together, see [Using Maia with External AI Agents](/refguide/maia-external-agents/).

## How Mendix CLI Changes an App {#how-it-works}

An agent works with Mendix CLI through two MCP tools. Each tool runs a short script on the Mendix model:

* `read` – runs a script on a copy of the model and then discards the copy. The agent uses it to answer questions and to preview a change.
* `apply` – makes a change as one transaction. Mendix CLI reports what changed and which errors and warnings the change caused.

Changes stay in memory until you ask the agent to save. Until then, Mendix CLI does not write to the *.mpr* file, so no change reaches your project by accident.

The errors and warnings use the codes and messages of Studio Pro. Mendix CLI reports everything that the Studio Pro consistency checker reports. It reports some problems under a more specific code of its own, and it adds checks that Studio Pro does not have.

The MCP server provides skills that teach the agent how to work with Mendix. The agent needs only a small entry skill, which tells it to ask the server for the other skills. For more information, see the [Adding the Entry Skill](/refguide/install-mendix-cli/#skills) section of *Install Mendix CLI*.

## Requirements {#requirements}

To read, check, and change a model, you need the following:

* System – A Mac with Apple silicon or a Windows x64 PC. For Linux (x64 and arm64), a package with only the command line is available.
* Project – A Mendix project of version 9 or above. Mendix CLI can also create a new app.
* Agent – Claude Code, Codex CLI, GitHub Copilot CLI, GitHub Copilot in Visual Studio Code, or Pi. Codex and Copilot need Node.js. You can connect other agents that support MCP manually.

To build and run apps, you also need the following:

* Build tools – Studio Pro of the same Mendix version as the Mendix CLI engine that you use, at the build of that engine or a later patch. On Windows and Linux, Mendix CLI can download MxBuild instead.
* Java – Java 25, for example [Eclipse Temurin 25](https://adoptium.net/temurin/releases/?version=25). Mendix CLI does not use the Java Development Kit (JDK) that comes with Studio Pro. On Windows, set `JAVA_HOME` to the JDK folder.

{{% todo %}}
Confirm which platforms are in the public beta. Internal notes from November 2026 say the Windows package was built on a Mac and had not yet run on Windows.
{{% /todo %}}

## Mendix Versions and Engines {#versions}

A Mendix CLI package contains an engine for each Mendix version that it supports. The engine is the part of Mendix CLI that reads and writes projects of that version. To list the engines in your package, run `mendix metamodels`.

Mendix CLI uses the newest engine unless you choose another one. It does not take the version from the project. The newest engine can open a project of an older version, but the project is read-only until its first save. That save upgrades the project to the engine's Mendix version, and keeps a copy of the original in the *.mendix-cache/cli* folder next to the project. After the upgrade, the project opens only in the Studio Pro version of that engine.

To keep a project at its own version, choose the engine for that version in one of the following ways:

* For a whole agent session, start the agent with the `MENDIX_METAMODEL` environment variable set to the version, for example `MENDIX_METAMODEL=11.16 claude`.
* For one command, add the `--metamodel` option, for example `mendix --metamodel 11.16 check App.mpr`.

{{% todo %}}
List the engines that the public beta package contains. The internal build of 2026-11-25 held 11.12, 11.16, and 11.17.
{{% /todo %}}

## Limitations {#limitations}

Mendix CLI has the following limitations:

* A clean check does not prove that an app is valid. Treat the result in Studio Pro as final.
* Do not change the same project in Studio Pro and through Mendix CLI at the same time. The last save overwrites the other's changes.
* Mendix CLI does not download modules from the Mendix Marketplace. Download the *.mpk* file and ask the agent to import it.
* Mendix CLI does not work with Git. Use your own version control tools.
* Keep your projects outside the temporary folder of your operating system. MxBuild treats a project in that folder as temporary and removes it after a build.

{{% todo %}}
Confirm whether apps with blob documents (documents that extensions define) can be opened, and whether creating apps from Marketplace templates is supported. The experimental release scope excluded both.
{{% /todo %}}

## Read More

* [Work with Mendix CLI](/refguide/work-with-mendix-cli/)
* [Mendix CLI Commands](/refguide/mendix-cli-commands/)
* [Agentic and Model-Driven Development](/refguide/agentic-development/)
