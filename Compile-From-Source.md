
Assuming you have done everything in 
[Required Dependencies (Compile From Source)](https://github.com/maxlandon/wiregost/wiki/Dependencies):

#### Build the thin server (for development)

```
$ ./go-assets.sh
$ make
```

#### Statically build the server with all dependencies
```
$ ./go-assets.sh
$ make static-macos
$ make static-linux
$ make static-windows
```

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
