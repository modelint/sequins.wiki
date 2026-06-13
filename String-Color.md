A kind of [[String Setting]] that maps the name of a [[String]] to a color. In this way we ensure that both the String and every [[Thread]] connected to it — at *either* endpoint, incoming or outgoing — take that matching color. This color overrides any graphics style defined for the associated String [[Material]].

When a single Thread connects two String-Colored strings, the tie-break reverts to an emanate-only policy: the **source (`from`) string's** color wins.

### Identifiers
1. Name + Setting + Diagram theme

References [[String Setting]]: the targeted String Name, the discriminator (`Setting` = `color`, of type `Color_Appearance`, for this subtype), and the owning [[Diagram Theme]].

### Attributes

#### Color

The color applied to the named String and every Thread connected to it at either endpoint.

**Type:** Color Name -> Name