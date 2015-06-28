# NodeRule
## What and Why

Dragon NaturallySpeaking has a limit of about 550 specs per active CCR grammar. After that, a BadGrammar error will occur. NodeRule is a way to sidestep that limit. By packing specs into nodes in a tree, and only activating part of the tree at a given time, it's possible to pack thousands of specs into a single grammar.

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

The NodeRule will reset itself to its initial state if either any of the final nodes are spoken or, if any unrelated [[Context Stack|contextstack]] action is spoken.

## Integration With the Status Window
If the [[status window|console]] is active, the NodeRule will use it to display hints about what the next available nodes are.

## Current Limitations
Currently, NodeRule is only capable of performing Dragonfly Text actions, but that could be easily extended to any Dragonfly action type.

## How to Create and Register a Node
### Making Your Own `HintNode`
### Registering Your NodeRule with CCR (optional)