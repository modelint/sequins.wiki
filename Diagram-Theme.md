We don't want the client application to required to send a lot of setup commands to specify diagram layout, canvas color, etc. each time it wants to create a Curtain Diagram.

Instead, we provide a way for the client to predefined the diagram settings it prefers and associate those settings with a name. This is what we call a _diagram theme_. And when the client wants to draw a new diagram it can supply the desired theme name.

If a client does not specify a theme, or no predefined theme can be located, we can just use a Sequins default theme.

### Identifiers
1. Name

### Attributes

#### Name

A descriptive name such as `elevator` which is what we when the model debugger client wants to draw an example elevator sequence diagram.

**Type:** Diagram Theme Type Name -> Name