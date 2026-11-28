# Strategy 

While the three core enterprise requirements let us establish the preventive controls necessary to secure your Databricks Data + AI Platform, monitoring provides the detection capabilities needed to validate these controls are functioning as intended. Even with robust authentication, restricted compute access, and secured storage, you'll need visibility into user behaviors that could indicate attempts to circumvent your established controls.

## Guide to Databricks Systems Tables

### Sample queries
Using the article "Improve Lakehouse Security Monitoring using System Tables in Databricks Unity Catalog", I followed the instructions and cloned the repository it offered. 

These flags multiple things including:
1. Repeated failed login attempts. 
2. Data Downloads from teh control plane: High number of downloads of resutls form notebooks, Databricsk SQL, Unity Catalog volumes, and MLflow as well as the exporitng of nothbooks in formats that may contain query results, within teh last 24 horus. 
3. IP Access list failures
4. Databricks Access to Customer Workspaces
5. Destructive Activities
6. Potential Privilege Escalation
7. Repeated Access to Secrets
And more. 


## Sources to explore:
- https://www.databricks.com/blog/detecting-credential-driven-attacks-databricks?utm_source=chatgpt.com


## Source in this overview

1. https://www.databricks.com/blog/unified-approach-data-exfiltration-protection-databricks?utm_source=chatgpt.com
2. https://www.databricks.com/blog/improve-lakehouse-security-monitoring-using-system-tables-databricks-unity-catalog
3. https://github.com/andyweaves/system-tables-audit-logs/blob/main/bundle/src/generate_alerts.py