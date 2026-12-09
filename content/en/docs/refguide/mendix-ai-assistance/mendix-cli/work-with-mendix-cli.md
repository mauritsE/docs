---
title: "Work with Mendix CLI"
url: /refguide/work-with-mendix-cli/
weight: 20
description: "Describes how to use Mendix CLI with your AI agent to explore, check, change, upgrade, build, and run a Mendix app."
---

## Introduction

After you [install Mendix CLI](/refguide/install-mendix-cli/), you work with it by asking your AI agent in plain language. The agent loads the skills of Mendix CLI when it needs them, so you do not have to name them.

This how-to shows you how to do the following:

* Explore, check, and change an app in a first session
* Upgrade an app to a newer Mendix version
* Create an app from a requirements document
* Build and run an app

## Prerequisites

Before starting this how-to, make sure you have the following:

* Mendix CLI installed and connected to your agent
* A copy of your project, or your project on a version control branch
* To build and run the app: the build tools and Java 25, as described in the [Setting Up the Build Tools](/refguide/install-mendix-cli/#build-tools) section of *Install Mendix CLI*

## Working in a First Session {#first-session}

To get to know Mendix CLI with your own app, follow these steps (replace *App.mpr* and the entity and page names with the ones in your app):

1. Start your agent in the folder of your project.
2. Ask the agent to describe the app, for example: "Use Mendix CLI to open ./App.mpr and summarize its modules, entities, and main user flows."
3. Ask the agent to check the app, for example: "Check the project and explain the five most serious findings." Compare the findings with the **Errors** pane in Studio Pro.
4. Ask the agent for a change, for example: "Add an Address entity with Street, City, and PostalCode, associate it with Customer, and add it to the Customer_NewEdit page. Show me the errors and the difference before you save."
5. Review the difference and the errors that the agent reports.
6. Ask the agent to save the project. Open the project in Studio Pro and look at the change.

Mendix CLI applies each change as one transaction, and the agent reports the errors and warnings that the change caused. Mendix CLI does not write to the *.mpr* file until you ask the agent to save. For more information, see the [How Mendix CLI Changes an App](/refguide/mendix-cli/#how-it-works) section of *Mendix CLI*.

{{% alert color="warning" %}}
Close the project in Studio Pro while the agent changes it through Mendix CLI. Otherwise, the last save overwrites the changes of the other.
{{% /alert %}}

## Upgrading an App {#upgrade}

Mendix CLI can upgrade a project from Mendix 9 or above to the Mendix version of its engine. For more information, see the [Mendix Versions and Engines](/refguide/mendix-cli/#versions) section of *Mendix CLI*.

To upgrade an app, follow these steps:

1. Ask the agent for an upgrade plan, for example: "Upgrade ./Legacy.mpr to the newest Mendix version that Mendix CLI holds. Show me the upgrade plan and ask before you save."
2. Review the plan. Until the save, the project is read-only.
3. Ask the agent to save. Mendix CLI backs up the original project in the *.mendix-cache/cli/upgrade* folder next to the project.
4. Ask the agent to list and fix what the upgrade left open.

After the upgrade, the project opens only in the Studio Pro version of the new Mendix version.

To see the upgrade plan without the agent and without writing anything, run the following command:

```shell
mendix convert -p ./Legacy.mpr --dry-run
```

## Creating an App from Requirements {#create-app}

Mendix CLI can create a new app. To create an app from a requirements document, follow these steps:

1. Put the requirements document, such as *prd.md*, in an empty folder.
2. Ask the agent to plan the app, for example: "Read prd.md and create a new Mendix app from it in ./Shop. List the roles, entities, pages, and microflows you plan, and ask me about anything unclear."
3. Answer the agent's questions and approve the plan.
4. Ask the agent to build the model, check the errors, save, build and run the app, and test the main flows.

For a large requirements document, ask for one area at a time.

{{% todo %}}
Confirm which template a new app starts from. The experimental release scope says new apps use the blank template that comes with Studio Pro, and not Marketplace templates.
{{% /todo %}}

## Building and Running an App {#build-run}

Building and running use the saved project. To build and run an app, ask the agent, for example: "Build and run the app and tell me which accounts I can sign in with."

When Mendix CLI runs an app with the built-in database, it stores the database in the *.mendix-cache/cli/run* folder next to the project. This way, your Studio Pro data does not change. If the `Default` configuration of the project points to another database, Mendix CLI warns you and still connects to it. Use a development or test database in that configuration.

To let the agent test the running app in a browser, install a browser automation tool for your agent, such as [Playwright CLI](https://github.com/microsoft/playwright-cli). Playwright CLI requires Node.js 20 or above.

### Troubleshooting {#troubleshooting}

The table below lists common problems when you build or run an app:

| Problem | Solution |
| --- | --- |
| A build fails because of a version mismatch. | Mendix CLI builds only with the build tools of the Mendix version of its engine. Install that Studio Pro version, or download MxBuild on Windows or Linux. |
| A build or run fails because of Java. | Install Java 25. Mendix CLI does not use the JDK that comes with Studio Pro. On Windows, check `JAVA_HOME`. |
| Sign-ins fail with HTTP 560 after several restarts. | Start the app with a fresh database. |
| A module from the Mendix Marketplace is missing. | Mendix CLI does not download modules from the Mendix Marketplace. Download the *.mpk* file and ask the agent to import it. |

## Read More

* [Mendix CLI Commands](/refguide/mendix-cli-commands/)
