## Client-side Installation & Setup

Before using the client shell, Ghost, some initialization and setup is needed.
 
Client-side initialization consists of:
* Creating a personal user directory `~/.wiregost`.
* Creating directories for client-side logs, workspaces, resources, modules, payloads and exports.
* Creating files for command history and client-side configuration (shell, directories, etc).
* Setting up client-side authentication parameters (these will allow use of the shell, and then, if
  recognized by a server, connection to it). These parameters will be stored in `.wiregost/.auth`

In the `/scripts` directory: 

`go run ghost_setup.go`

This will create the directories and files, and then will prompt user to enter username and password.

----
You can re-run this script each time you want to reinitialize your configuration, but:

**BEWARE: At this point of development, the script will automatically overwrite the command history file and configuration file. Don't do it unless you are sure and that you have copied the fies you wanted to keep !**

Once you have run the script, the client shell can be used.
