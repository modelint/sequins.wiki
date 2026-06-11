A single placement of a named [[String]] on the diagram. Each String Position belongs to one [[String Appearance]] (see [[R25]]); because an appearance can occupy several positions, the same String may be placed in more than one spot.

### Identifiers
1. Name + Setting + Diagram theme + Boundary + Offset

The first three components reference the owning [[String Appearance]] (see [[R25]]). `Boundary` and `Offset` pinpoint this individual placement, so one appearance can hold several positions as long as their locations differ.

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