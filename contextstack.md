# The Context Stack
Caster augments the Dragonfly command model via the context stack. The context stack is an object which stores Dragonfly commands as they are spoken, then decides how to execute them, and whether to execute them, based on its history of spoken commands. This enables a number of new features.

**New Actions**
* [RegisteredAction](#registeredaction)
* [ContextSeeker](#contextseeker)
* [AsynchronousAction](#asynchronousaction)

**New Features**
* [Command Consumption](#command-consumption)
* [Asynchronous and Context-Seeking Commands](#asynchronous-and-context-seeking-commands)
* [Status Window Integration](#status-window-integration)
* [Sophisticated "Undo" Behavior](#sophisticated-undo-behavior)

***

## RegisteredAction
A RegisteredAction wraps a Dragonfly action. When Dragonfly executes the RegisteredAction, an object representing it is passed to the context stack, which then figures out what to do with it. It is used as follows.

    "some spec":        RegisteredAction(Key("c-f"), rdescript="Find")

RegisteredAction has a number of optional parameters which affect its processing in the context stack.
* `rspec` - registers this command as a key which is able to trigger specific behavior in ContextSeekers and AsynchronousActions
* `rdescript` - the description of this command which will appear in the status window if it is active
* `rundo` - another Dragonfly action which is used to undo the base action (not implemented yet)
* `show` - whether or not to show the `rdescript` in the status window