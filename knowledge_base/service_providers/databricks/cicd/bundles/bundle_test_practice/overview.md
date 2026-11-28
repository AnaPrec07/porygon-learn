# In practice Observations

I had created the bundle with the CICD, however I saw that the pipeline code went to a .bundle folder inside users folder. Not an actual git folder in my worksapce. When I clicked on edit pipeline in the UI it prompted me to create a git folder and I accepted. This created the git folder. I am confussed because I thought that already existed. 

It seems that when it deployes it deploys with a target inside the .bundle folder. This way you do have inside the .bundle a file for the dev and prod targets. This is kind of interesting not going to lie. 