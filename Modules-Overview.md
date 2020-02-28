
As said previously when presenting Payload modules, Wiregost gives a consequent part of its functionality through its Modules.

At the moment, two types of Modules are usable in Wiregost (Payload and Post), and one type allows you to easily write new ones (Post).

This page is an overview of the code through which Modules are implemented, and used.

## Modules are an interface

In order to provide extensible module functionality through functions and properties, we leverage Go interfaces: this way, we can make many
types of modules, or extend them easily, while retaining the capacity of the client to run them as well.

The Module interface is the following:

```go
type Module interface {
	Init(int32) error
	Run(string) (string, error)
	SetOption(string, string)
	ToProtobuf() *pb.Module
}
```

```go
Init(int32) error
```
When a module is loaded onto a user's module stack, it inits itself by parsing its metadata file (`metadata.json`) and by
registering the ModuleUserID (int32) to the module. This ModuleUserID is a unique number produced by each connected console.
When a module produces events (we'll see events below), it specifies the ModuleUserID. When all consoles receive the event, only
the console that ran the module will print the event.

```go
Run(string) (string, error)
```
When the client console 'runs' the module, its sends its command to the module. Because payload modules have several commands for
either spawning listeners or compiling implants, they make use of the `string` parameter for dispatching to the good function.
While you module must thus have this `Run(command string) (result string, err error)` function, it is obliged to make use of this parameter
We'll see below how to use the return values `string` and `error`, in conjunction with Module Events.


```go
SetOption(string, string)
```
When you set a module's option in the console, the server-side Module object uses this function to set the option to the given value.

```go
ToProtobuf() *pb.Module
```
When you load a module onto the stack and after it has inited itself, the Server will use this function to send the Module to the console.
