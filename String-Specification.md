The kinds of [[Beads]], if any, that may be attached to a [[String]] as well as the name of a String are established by a String Template. Each individual String may feature different arrangements of Beads, but all of those Beads must be defined by that String's specification.

The name of each String is also determined, at least in part, by its specification as well.

### Use case:

For a sequence diagram let's say that some actor is involved an a chronological sequence of interactions among other actors.

We can visualize the timeline where that actor emits and receives messages as a vertical line. This is referred to as a _lifeline_ in UML and SysML sequence diagramming terminology.  Here we will think of it as a _string_.

In fact, the same actor can appear more than once in the same diagram. There is still only one actor, but it is often convenient to split that actor out as multiple strings so that we can minimize the number of strings overlapped when multiple actors are interacting with the same destination.

So we make a distinction between a String Specification and the horizontal placement of each correponding String.

Let's say that we have a String Specification defining a UI domain.  Since there are multiple interactions with the UI among many other Actors.

### Identifiers
1. Name

### Attributes

#### Name

A descriptive name such as `UI` or `Aircraft`. In an xUML sequence diagram, the name may correspond to a class, esternal enitity, or domain name.

**Type:** String Spec Name