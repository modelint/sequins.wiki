We often reuse the same bead graphics and text at multiple positions on the same [[String]].  Consider a bead rectangle with the text `CLOSING` representing an elevator door state. That state is re-entered as the door cycles through its lifecycle. And if there is a separate lifeline for each door state machine instance, doors 1 and 2 let's say, the same bead image will reappear on multiple Strings and string positions.

We use the term _bead color_ to refer to whatever combination of text and graphics is painted on a [[Bead]]. This could be as simple as text on a filled rectangle or might be an icon or any media. You might want to see an actual elevator cabin with closed doors as a bead, for example.

So a _bead color_ is not referring to an actual color, but a notational element of the same type and the same content appearing multiple times on the same or different Strings.

### Identifiers
1. Name + Bead material + Curtain style

A color name is unique only for the same [[Bead Material]].

### Attributes

#### Name

Any descriptive name, keeping in mind that the goal is to associate a Bead Color with a graphical bead specification somewhere. In the xUML case, this will likely be a name constructed from two inputs, a class or relationship name and a state name. A string like `Door:OPENING` or `R53:Assigning` could serve as names.

**Type:** Bead Color Name -> Descriptive Name