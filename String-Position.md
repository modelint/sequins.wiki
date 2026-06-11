A kind of [[String Setting]] that fixes where a named [[String]] is placed on the diagram. Rather than relying on the default left-to-right ordering, a theme can pin a String to a particular side and offset so that recurring Strings always appear in the same place.

### Identifiers
1. Name + Setting + Diagram theme

Inherited from [[String Setting]]: the targeted String Name, the discriminator (`Setting` = `position` for this subtype), and the owning [[Diagram Theme]].

### Attributes

#### Boundary

The side of the diagram the String is positioned against.

The values are either L (left) or R (right).

**Type:** L_R

#### Offset

How far the String is shifted from the boundary, counted in String positions.

0 aligns with the L or R boundary, -1 is one position to the left and 2 is two positions to the right, both relative to the
stated boundary.

**Type:** Integer