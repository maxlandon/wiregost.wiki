
You can list and add users to a Wiregost C2 server.

To list the users and then add one:

![User-Add](./.pics/user-add.png)

We just added a user named Gandalf, with address:port of the server, and by specifying it is not
the default server the user would connect to (he can still change this himself by editing the file)

We now have 3 users:

![User-List](./.pics/user-list.png)


The config file for Gandalf is now in `~/.wiregost/users/` as `Gandalf_192.168.1.18.cfg`.
