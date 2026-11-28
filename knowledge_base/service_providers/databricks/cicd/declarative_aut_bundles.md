# Declarative Automation Bundles for CICD

Declarative Automation Bundles (formerly known as Databricks Asset Bundles) are a tool to facilitate the adoption of software engineering best practices, including source control, code review, testing, and continuous integration and delivery (CI/CD), for your data and AI projects. Bundles provide a way to include metadata alongside your project's source files and make it possible to describe Databricks resources such as jobs and pipelines as source files. Ultimately a bundle is an end-to-end definition of a project, including how the project should be structured, tested, and deployed. This makes it easier to collaborate on projects during active development.

Collection of `yaml` files is the best way to summarize it:
1. Code
2. Resources themselves
3. Execution environment

All three come in a component via a `bundle.yaml` file. Acts as an orchestrator of what gets deployed. 

The bundle definition file is composed on all the resources you want to deploy to your target environemtn as well as the environetnconfigurations. 
You can do base overwrites at the target level. 
This `bundle.yaml` file is the same as the `databricks.yaml` file I automatically got created when I did the new project with the extension. 
