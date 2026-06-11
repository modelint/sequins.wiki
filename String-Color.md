A kind of [[String Setting]] that maps the name of a [[String]] to a color. In this way we ensure that both the String and any [[Thread]]s emanating from the String have a matching color. This color overrides any graphics style defined for the associated String [[Material]].

### Identifiers
1. Name + Setting + Diagram theme

Inherited from [[String Setting]]: the targeted String Name, the discriminator (`Setting` = `color`, of type `Color_Appearance`, for this subtype), and the owning [[Diagram Theme]].

### Attributes

#### Color

The color applied to the named String and its emanating Threads.

**Type:** Color Name -> Name