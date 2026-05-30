_Bead material_ defines the kinds of beads available for use in a given [[Curtain Style]].

For an xUML Sequence Diagram, for example, there is actually only one such bead and it represents the period of time when an instance of a state machine is in a particular state.  So for that Curtain Style, we would define the `state` Bead Material.

### Identifiers
1. Name + Curtain style

### Attributes

#### Min Size

When the bead is drawn as a rectangle with interior text, this is the minimum width and height

**Type:** Rect Size

#### Standard Size

When the bead is drawn as a rectangle with interior text, this is the size to use when there is enough room for the interior text.  Otherwise the bead rectangle might be larger to accommodate the extra text.

**Type:** Rect Size

