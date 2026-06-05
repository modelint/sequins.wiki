Sequins outputs all text and graphics as a single _curtain diagram_.  For now, at least, that will always be a sequence diagram conforming to some standard.                                  

### Identifiers
1. ID

There is only one diagram output at a time, so the ID represents that diagram.

### Attributes

#### ID

There is only one instance, so this value is arbitrary. For modeling purposes you can imagine it as a standard ID such as `CD1`.
(curtain diagram 1)

**Type:** Diagram ID

#### Origin

The upper left corner of the diagram positioned relative to the overall [[Canvas]]. This value is derived from the Canvas top and left padding values.

**Type:** Position

#### Size

You can imagine shrink-wrapping the boundaries to envelope all rendered Elements to get this rectangle.

**Type:** Rect Size

#### Rod height

This is the vertical distance from the top of the diagram to the height where all unbounded Strings begin to project downward. It coincides with the bottom of the **Layout.String top gutter**.

**Type:** Distance

#### Compressed

When compressed, we reduce the vertical spacing as much as possible using the Layout parameters and position Beads vertically using the **Bead.Compressed depth**. If uncompressed, we place Beads using the **Bead.Absolute depth**.

**Type:** Boolean

#### Thread color match

If set, and there is an override is specified for the source [[String]], Use this color also to override the default [[Thread]] color. In this way all Threads emanating from the same String have matching colors that also match the String color.

**Type:** Boolean
