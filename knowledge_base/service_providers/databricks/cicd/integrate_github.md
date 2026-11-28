# Integrate Github

To integrate Github to my CICD with GitHub actions, I needed to give my databricks account github credentials. I did this by going to my user and then clicking settings. Then there I clicked on my linked account and provided databricks with my github credentials. 

I protected the main branch with the objective of having the CI behave like a propper CI. 
My next step is to create a service principal for my github as opposed to using my own.

I setted it up by adding secrets to the secrets and variables inside the settings of my github repository. I added the DATABRICKS_HOST and the DATABRICKS_CLIENT_ID. Before poceeding, I also created.