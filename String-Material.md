The kinds of beads that may be placed on a [[String]] and the linear properties of the String itself are determined by its _string material_.

For example, 

Each individual String may feature different arrangements of Beads, but all of those Beads must be defined by that String's material.

We also distinguish between Strings that span the full height of a diagram and bounded Strings that span a subset of the height.

The name of each String is also determined, at least in part, by its specification as well.


### Use cases:

For a sequence diagram let's say that some actor is involved an a chronological sequence of interactions among other actors.

We can visualize the timeline where that actor emits and receives messages as a vertical line. This is referred to as a _lifeline_ in UML and SysML sequence diagramming terminology.  Graphically we visualize it as a hanging _string_.

There are various reasons why the same actor may need to appear in more than one string on the same diagram. Perhaps multiple instances of the actor are represented.  Or to prevent too many overlapping horizontal [[Thread]]s it may be convenient to repeat the same actor in more than one horizontal position.  A user interface actor, for example, might be available on both the left and right sides of a diagram for easy access.

### Identifiers
1. Name

### Attributes

#### Name

A descriptive name such as `UI` or `Aircraft`. In an xUML sequence diagram, the name may correspond to a class, esternal enitity, or domain name.

**Type:** String Spec Name

#### Bounded

Some Strings are unbounded in that they span the height of the diagram while others span a subset of the height.

On a sequence diagram we may show that an instance is created at one point and then deleted later on.

**Type:** Boolean
