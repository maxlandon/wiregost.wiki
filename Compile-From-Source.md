
Assuming you have done everything in 
[Required Dependencies (Compile From Source)](https://github.com/maxlandon/wiregost/wiki/Dependencies):

## C2 Server

#### Build the thin server (for development)

```
$ ./go-assets.sh
$ make
```

#### Statically build the server with all dependencies
```
$ ./go-assets.sh
$ make static-server-macos
$ make static-server-linux
$ make static-server-windows
```

## Data Service
```
$ make data-service-macos
$ make data-service--linux
$ make data-service-windows
```

## Console
```
$ make console-macos
$ make console--linux
$ make console-windows
```

**NOTE**: *For some reason, running `make <server>` then `make <console>`, etc.. will erase the previously generated
binary. So you should chain the make command like this: `make <server> <console> <data-service>`.*

#### Windows Builds

As previously said in 
[Required Dependencies (Compile From Source)](https://github.com/maxlandon/wiregost/wiki/Dependencies):


If all you have is a Windows machine, the easiest way to build Sliver is using 
[WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10) and following 
the Linux instructions above. However, the `sliver-server` cannot be run directly 
under WSL (database limitations), so you'll want to use WSL to cross-compile a 
native Windows binary `make static-windows` and copy it to your Windows file system 
(i.e. `/mnt/c/Users/foo/Desktop`) and run it using a terminal that supports ANSI 
sequences such as the [Windows Terminal](https://github.com/microsoft/terminal).
