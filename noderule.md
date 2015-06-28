# NodeRule
**Contents**
* [What and Why](#what-and-why)
* [Integration With the Status Window](#integration-with-the-status-window)
* [Current Limitations](#current-limitations)
* [How to Create and Register a Node](#how-to-create-and-register-a-node)

***
## What and Why

Dragon NaturallySpeaking has a limit of about 550 specs per active CCR grammar. After that, a BadGrammar error will occur. NodeRule is a way to sidestep that limit. By packing specs into nodes in a tree, and only activating part of the tree at a given time, it's possible to include thousands of specs in a single grammar.

So, let's say for example that I want to be able to speak any of the following command chains, where the letters represent specs.

    a         | a f o     | b g p
    a d       | a f o q   | c
    a d m     | a f o r   | c h
    a e       | a f o s   | c i
    a f       | b         | 
    a f n     | b g       | 

That's sixteen specs getting added. Since a lot of them will only be spoken after others, this command set fits well into a tree structure. (Not all command sets will.) The number of specs in the active CCR grammar from this command set can be reduced by only keeping a certain number of levels of the tree structure open (speakable) at a given time.

![](https://github.com/synkarius/caster/blob/master/caster/doc/img/noderule1.png) 

In the above diagram, the first two levels of the tree are active. This means I can speak these specs:

    a         | c
    a d       | c h
    a e       | c i
    a f       | 
    b         | 
    b g       | 

If I then speak spec (a), it's effect occurs, and the NodeRule updates itself so that the active nodes look like the diagram below.

![](https://github.com/synkarius/caster/blob/master/caster/doc/img/noderule2.png) 

If I had spoken (a d) instead, only (m) would have been available next.

The NodeRule will reset itself to its initial state if either any of the final nodes are spoken or, if any unrelated [[Context Stack|contextstack]] action is spoken.

## Integration With the Status Window
If the [[status window|console]] is active, the NodeRule will use it to display hints about what the next available nodes are.

## Current Limitations
Currently, NodeRule is only capable of performing Dragonfly Text actions, but that could be easily extended to any Dragonfly action type.

## How to Create and Register a Node
### Making Your Own `HintNode`
To create a NodeRule, you first have to create a [HintNode](https://github.com/synkarius/caster/blob/master/caster/lib/dfplus/hint/hintnode.py) which will be passed into the NodeRule constructor. For examples, look at the [nodes directory](https://github.com/synkarius/caster/tree/master/caster/lib/dfplus/hint/nodes). A HintNode basically looks like this:

    HintNode("<text to print>", [<child nodes>], ["<spec 1>", "<spec 2 etc.>"])

Some further explanation:
* `<text to print>` - a string, the same thing that would be passed into the constructor of a Dragonfly Text action. Extras and defaults will be generated automatically for Dictation and IntegerRef Dragonfly types. Choices and other Dragonfly extras are not supported yet. To use Dictation and IntegerRef in your HintNode text, just add either `%(whatever)s` or `%(whatever)d` to the text, just like you would in Dragonfly. Make sure to include the corresponding `<whatever>` in the HintNode's spec list if you put extras in the text.
* `<child nodes>` - a list of HintNodes, which may themselves have child nodes, etc.
* `<spec 1> etc.` - a list of specs. In Dragonfly, you could use the `|` operator for this. With HintNode, it should be a list instead. The spec list is optional and will be created from the text if it is not provided and the text is pronounceable.

A few examples:

    HintNode("hello node", [], ["hello node"])
    HintNode("goodbye", [])
    HintNode("has children", [HintNode("Fred", []), HintNode("Sally", [])])
    HintNode("has an integer extra %(i)d", [], ["something <i>"])

### Registering Your NodeRule with CCR (optional)
The topmost node will be treated a little differently than the rest.
* Its text/spec will not be used to create any commands. They will be ignored in this regard. Instead, its text will be used to create the enable/disable commands if you register it with CCR.
* Its immediate children will be treated as top-level nodes, and it is to them that the NodeRule will reset, when it resets.

A NodeRule can be added to a normal Dragonfly grammar. However, if you wish to add one to the global Caster CCR grammar, you must register it by adding its HintNode to the list in [_nodes.py](https://github.com/synkarius/caster/blob/master/caster/lib/dfplus/hint/_nodes.py). Then, a NodeRule will be generated for that HintNode the next time you reboot Dragon NaturallySpeaking, and you can enable or disable it by saying "enable \<topmost node name\>" or "disable \<topmost node name\>".