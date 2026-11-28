# Databricks Extension

This is to serve as a starting point to write down what I see in practice. 

I was able to install the extension and start a new project in an emptoy repository. I am configuring the cluster by just selecting "serverless". 
I saw that they python environment wasn't set and apaprently I needed to isntall the databricks-connect package, which I'0m doing now. 

## Bundles

Databricks bundles are declared in the databricks.yaml file, which I was able to see. It has the name of the project. I don't yet see it in the extension section for bundles because I'm not sure which one is it. 

I did create a catalog called `bundle_test` for this, and I had each individual user have their own schemas, which I'm still not sure if its optimal but was recommended by the extension as optimal, wo I am following for now. I opened my databirkcs workspace and I don't yet see the test_bundle created. It may be becasue I dont yet have the databricks.connect. 

Note that I needed to pen the vs code with the created project being the project root and I had the project root be the folder at which the root was. This was what fixed my environment issue. That and swithcing to python 3.12 so that I could use the correct databricks-connect version. This is a current limiteation of the system. 

I also needed to install code command in my vscode's PATH so that I could build and use hte SSH tunnel with my personal OATH authentication.
The terminal says that it is uplaoding binaries, which means that likely this is what will build the new databricks.yaml in my worksapce. 

## SSH Tunnel

The SSH tunnel opens a visual studio code that mirrors my workspace. 