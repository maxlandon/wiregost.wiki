
Some core commands are available to client console:

----
#### Input mode

Two input modes are available in the console: Vim or Emacs.
Here is how you can see how to change the input modes, and what are the effects on the prompt:

![Input-Mode](./.pics/input-mode.png)

You will notice that the input line, in Vim mode, indicates `[I]`, for Insert Mode.
This indicator disappears when the shell is in Emacs mode

----
#### Shell usage

The `!` command allows you to use your shell transparently through the Wiregost console:

![Transparent-Shell](./.pics/transparent-shell.png)


----
#### Current directory

The shell command does not allow you to change the current working directory *as seen by the console*.
For doing this:

![Change-directory](./.pics/change-directory.png)


----
#### Resource files

Resource files are the equivalent of Metasploit's resource.rc files, which are list of commands that are executed sequentially when the resource
file is loaded in the console. These files are in the `resource/` directory. 

You can make a resource file named `spawn_listener.rc` with the last 4 commands by using:
![Resource-make](./.pics/resource-make.png)


You can then load it and execute each of these commands:
![Resource-load](./.pics/resource-load.png)

In the present case, the resource will:
* print a help
* load a payload module
* set an option in it
* start a listener
