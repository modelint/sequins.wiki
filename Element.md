Each unit of notation rendered at a specific location on a [[Curtain Diagram]] is an _element_.

### Identifiers
1. ID

We assign a unique id, regardless of type, to each Element. Technically, the ID is unique to a [[Curtain Diagram]] within the scope of a single digram rendering, but Sequins only manages and outputs a single diagram at a time so we can just use this single attribute as the effective identifier.

### Attributes

#### Override color

Colors are normally chosen by the model drawing layer, such as Tablet, which looks up a predefined style and presentation (theme). We often want to highlight one or more Elements with special colors so that they stand out.

In an xUML Sequence Diagram, for example, we like to designated external actors with specific colors. If we want the UI actor's lifeline to be lime green, for example, we may also want all Threads connecting to that lifeline to match that color.

**Type:** Color Name