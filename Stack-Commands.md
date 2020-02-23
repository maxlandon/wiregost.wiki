The Module Stack serves as a sort of "draft table" in which are loaded some modules (exploit, payload,
auxiliary, etc...)

Each workspace holds a different list of module stacks (one stack, per user, per workspace).

You can load a module onto the stack by doing:

![Module-Load](./.pics/module-load.png)

You can list modules on the stack:

![Stack-Show](./.pics/stack-show.png)

You can pop either: the current module (see here), or any of the modules on the stack (see Completions):

![Stack-Pop](./.pics/stack-pop.png)

*Notice that when popping the current module, the stack will fallback on the last loaded module.*

You can also simply back from the current module, without unloading it from the stack by typing `back`

![Stack-Back](./.pics/stack-back.png)


### Stack Completions

When using the `stack` main command, whether it be `stack pop` or `stack use`, modules currently loaded onto it
will be completed.

For instance, the `stack use` is just a more handy way to have only loaded modules being completed, instead of all 
modules existing in Wiregost !

![Stack-Completion](./.pics/stack-completion.png)
