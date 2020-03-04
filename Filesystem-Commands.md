
The implant has obviously some commands for using/managing the target's file system:

Changing the implant's current working directory (filesystem autocompletion):

![Agent-Cd](./.pics/agent-cd.png)

Listing files in a directory, and then moving it one of these subdirs (filesystem autocompletion):

![ls-and-cd](./.pics/ls-and-cd.png)

Creating a new directory:

![agent-mkdir](./.pics/agent-mkdir.png)

In which we will upload our Wiregost Makefile (why not?):

![agent-upload](./.pics/agent-upload.png)

Then, we go back to previous directory and download another implant that has been left here:

![agent-download](./.pics/agent-download.png)

By the way, we can display files:

![agent-cat](./.pics/agent-cat.png)

We don't forget to remove the directory we created (not very opsec to leave the Makefile on-site)

![agent-rm](./.pics/agent-rm.png)
