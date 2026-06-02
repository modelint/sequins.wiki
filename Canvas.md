The _canvas_ defines a drawing surface for [[Curtain Diagram]]s as well as any additional annotation, titles, title blocks and other non-Curtain Diagram content. A Curtain Diagrarm is then placed at some position within the Canvas.

[[images/canvas-5.png]]

The Canvas also defines a variety of measurements to position the Elements in a Curtain Diagram.

And any layout properties that can be applied to a Curtain Diagram as a whole are also included.

[[images/canvas-10.png]]

### Identifiers
1. ID

### Attributes

#### ID

There is only one instance, so we'll just use a standard ID such as L1.

**Type:** Layout ID

#### Min bead separation

The distance between two adjacent [[Bead]]s on the same [[String]] should not be so small that they are right on top of each other. So we define a safe margin to keep them clearly separated.

**Type:** Distance

#### Min string span

The distance between two adjacent Beads on the same String should not be so small that they are right on top of each other. So we define a safe margin to keep them clearly separated.

**Type:** Distance

#### Min bead size

The mimimum height and width of a Bead.

**Type:** Rectangle

#### Min thread separation

The mimimum distance above and below a Thread where no text or other Thread may intrude.

**Type:** Distance

#### Thread color match

If set, and there is an override is specified for the source [[String]], Use this color also to override the default [[Thread]] color. In this way all Threads emanating from the same String have matching colors that also match the String color.

**Type:** Boolean