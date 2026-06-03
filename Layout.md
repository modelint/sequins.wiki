The diagram _layout_ specifes spacing, margins, gutters, sizes and so forth to organize the relative sizing and spacing of [[Element]]s.

[[images/layout-10.png]]

### Identifiers
1. Name

### Attributes

#### Name

This name describes the purpose or usage of the Layout so that it can be easily selected from a library.

Example names might be: `Compact`, `Wide bead` and so forth.

**Type:** Layout Name -> Descriptive Name

#### String top gutter

We specify a small vertical gap between bottom of the lowest text naming each String at the top of the diagram to the height where the Strings begin projecting downward. No String may intrude above this gutter.

**Type:** Distance

#### String bottom gutter

We specify a small vertical gap between the bottom of the lowest Element in the diagram to the bottom diagram boundary.

**Type:** Distance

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