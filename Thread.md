A _thread_ represents an interaction originating on one [[String]] leading to another. For now at least we do not support the idea of a String interacting with itself.

In a typical xUML use case, a Thread represents a signal issued from some state, represented by a [[Bead]], toward a gap between two other Beads on a different string representing a transition between the states.  There are several other cases, but all examples of interactions of one sort or another.

Visually, a Thread is simply a directional line pointing from a location on one String to a location on some other String.

### Identifiers
1. Knot

### Attributes

#### Label

**Type:** Thread Label

#### Material

A Thread's material is just an extension of our textile metaphor referring to the intended usage of the Thread.  For example, an xUML Thread could represent a signal, an external event, a synchronous domain operation, an implicit asynchronous interaction, and so forth. From our layout perspective we just need a way to provide different variations of a Thread that can be mapped to an appropriate visual presentation such as a color or line style.

**Type:** Material Name

#### Height

The overall height of the Thread based on the minimum thread separation and the height of any associated label.

#### Orientation

Threads are directional, and either extend outward from the Knot or into the Knot. A value of 'knot' means that the Thread points toward the Knot.

**Type:** Knot_String -> Symbol[ knot | string ]

