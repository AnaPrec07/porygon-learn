# Agent Bricks

The Agent Bricks CLI scaffolds a local project from a framework template, with the runtime, tests, and an optional chat UI already wired up. You write the application logic (model, tools, and prompts), and the CLI runs it locally and deploys it. The declarative agent.toml file is the source of truth for the Databricks-managed resources that your agent depends on, such as tools, memory, sessions, and tracing. agentbricks deploy reads it to provision and wire everything up.

Three commands take an agent from a blank directory to production:

- agentbricks init scaffolds the project and writes agent.toml.
- agentbricks dev runs the agent locally, using the same runtime and environment that Databricks uses.
- agentbricks deploy provisions the declared resources and rolls out the deployment.

My actions: 
1. I went to my desktop and did agentbricks init. This opened up a visual studio code for me to start using agaents in databricks. 
2. Running agentbricks dev started downloading me all the packages that I needed. 

I needed to set up my profile in the .env file. After running agentbricks dev it gives me a UI very similar to the one of google adk for local development which is good to know. 

I am learning that the code databricks generates uses langraph specifically. It specifically uses it from LangChain's create_agent helplerr, which bundles a LanGraph graph.