_Bead material_ defines the kinds of [[Bead]]s available for use in a given [[Curtain Style]].

For an xUML Sequence Diagram, for example, there is actually only one such type of Bead and it represents the period of time when an instance of a state machine is in a particular state.  So for that Curtain Style, we would define the `state` Bead Material.

A bead is typically depicted as a filled retangle with text inside. But any other kind of shape could be specified. Also an image or an animation or any other media could be used instead.  The specific visualization will be configured in the model drawing layer such as [Tablet](https://github.com/modelint/tablet-svg).

### Identifiers
1. Name + Curtain style

### Attributes

#### Min Size

When the bead is drawn as a rectangle with interior text, this is the minimum width and height. So even if there is very little text inside the bead rectangle it won't be sized all the way down.  This feature can be overriden by the [[Layout]] or other parameters.

**Type:** Rect Size

#### Standard Size

When the bead is drawn as a rectangle with interior text, this is the size to use when there is enough room for the interior text.  Otherwise the bead rectangle might be larger to accommodate the extra text.  This feature can be overidden by the [[Layout]] or other parameters.

**Type:** Rect Size

