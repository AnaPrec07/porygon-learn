# Durable Agent Server

## Dev vs prod

The managed runtime keeps invocation state and events in memory during agentbricks dev. Deployment attaches a persistent Runtime Store, so invocation state and events survive process loss and interrupted work can be recovered.

An agent server is the library that turns your agent code into a service. It wraps the agent loop in an HTTP server, defines the API that clients call to run the agent, manages client connections, and determines what happens when a run is interrupted. The agent server runs on the agent runtime. 
