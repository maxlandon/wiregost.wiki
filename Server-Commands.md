As explained in other parts of the Documentation, WireGost works according to a client-server model.
Therefore, some commands and parameters are specific to Server control and|or information.

You can list the available C2 Servers (which incidentally are the list of configs in your `~/.wiregost-client/configs/` dir) by doing:

![Server-List](./.pics/server-list.png)

You can also connect to one of these servers by using `server connect`. 

![Server-Connect](./.pics/server-connect.png)

**NOTE**: There is auto-completion for the `connect` command, with available servers. The `localhost:1708 as wiregost` is completed **AND
NEEDED** for selecting the correct C2 Server (in case you have different servers with the same host:port)
