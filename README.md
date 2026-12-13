# Java and AI on Azure Container Apps

This fork accompanies the **Java and AI** lab series. It contains a Jekyll guide, a Spring Petclinic microservices sample, and the Azure infrastructure used to deploy the sample to Azure Container Apps and integrate Azure OpenAI.

The linked [lab guide](https://azure-samples.github.io/java-on-aca/) is documentation for the exercises; it is not a live Petclinic demo.

## Architecture

```mermaid
flowchart LR
  browser[Petclinic UI] --> gateway[API Gateway]
  gateway --> customers[Customers service]
  gateway --> vets[Vets service]
  gateway --> visits[Visits service]
  gateway --> agent[Chat agent]
  agent --> customers
  agent --> vets
  agent --> visits
  customers --> mysql[MySQL Flexible Server]
  vets --> mysql
  visits --> mysql
  agent --> openai[Azure OpenAI]
  agent --> terms[Petclinic Terms of Use<br/>in-memory vector retrieval]
  config[Spring Cloud Config] --> gateway
  config --> customers
  config --> vets
  config --> visits
  config --> agent
  discovery[Eureka discovery] --> gateway
  discovery --> customers
  discovery --> vets
  discovery --> visits
  discovery --> agent

  azd[Azure Developer CLI] --> bicep[Bicep infrastructure]
  bicep --> aca[Azure Container Apps environment]
  aca -. hosts .-> gateway
  aca -. hosts .-> customers
  aca -. hosts .-> vets
  aca -. hosts .-> visits
  aca -. hosts .-> agent
```

The chat agent uses Spring AI with Azure OpenAI, keeps conversation history in memory, retrieves from the packaged Terms of Use text, and exposes function calls for Petclinic owner, pet, vet, and visit operations. This is a lab workload; review the code and add appropriate controls before any production use.

## Stack

| Area | Technologies in this repository |
|---|---|
| Application | Java 17, Maven, Spring Boot 3.2.5, Spring Cloud 2023.0.1 |
| AI | Spring AI Azure OpenAI integration; Azure OpenAI chat and embedding deployments |
| Azure | Azure Container Apps, Bicep, `azd`, Azure Container Registry, MySQL Flexible Server, managed identity, Azure OpenAI |
| Monitoring | Log Analytics, Application Insights, Azure Managed Grafana |
| Documentation | Jekyll and Just the Docs |

## Repository layout

```text
docs/                 Lab lessons
src/                  Maven multi-module Petclinic services and chat agent
config/               Spring Cloud service configuration
infra/bicep/          Azure resource and Container Apps definitions
azure.yaml            Azure Developer CLI service manifest
index.md, install.md  Jekyll guide entry points
.github/workflows/    Maven, Pages, and manual Azure workflows
```

## Start the lab

Follow the [installation guide](https://azure-samples.github.io/java-on-aca/install.html) before deploying. It covers development environment setup, Azure subscription requirements, and prerequisite resource provisioning. The lab requires an Azure subscription with resource-creation permissions.

To build the Java modules and run their Maven tests from the repository root:

```sh
./src/mvnw -B -f src/pom.xml package
```

On Windows:

```powershell
.\src\mvnw.cmd -B -f src\pom.xml package
```

The Maven package lifecycle runs the module tests. The same build is configured in `.github/workflows/maven-build.yml` for changes under `src/`.

## Security and license

This sample is for educational use. Review the application and configuration and add suitable security controls before using it in production. The repository is licensed under MIT; see [`LICENSE.md`](LICENSE.md).

