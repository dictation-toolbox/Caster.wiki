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
