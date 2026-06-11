A kind of [[String Setting]] that fixes where a named [[String]] is placed on the diagram. Rather than relying on the default left-to-right ordering, a theme can pin a String to a particular side and offset so that recurring Strings always appear in the same place.

### Identifiers
1. Name + Setting + Diagram theme

Inherited from [[String Setting]]: the targeted String Name, the discriminator (`Setting` = `position` for this subtype), and the owning [[Diagram Theme]].

### Attributes

#### Boundary

The side of the diagram the String is positioned against.

**Type:** Side

#### Offset

How far the String is shifted from the boundary, counted in String positions.

**Type:** Integer