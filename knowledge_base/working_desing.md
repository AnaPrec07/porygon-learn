## This is my working design for the trigger

Have auto loader as a pipeline from s3 to the delta tables at the data lake. This will eliminate all the file loaders teps in the notebooks. IT will also enable the use of the monitoring and other good things that pipelines bring. This is definitely a focus for me shortly. 
Then have the queue that Joel designed be the actual trigger. Never the less the process coms with autoloader. Maybe even batch with that trigger. Lets explore shortly. 

## Why asset bundles:

Some ideal scenarios for bundles include:
- Set organizational standards for new projects by authoring custom bundle templates that include default permissions, service principals, and CI/CD configurations.