A String Setting predefines how a named [[String]] should be rendered under a given [[Diagram Theme]]. A setting either fixes the String's color (see [[String Color]]) or its placement (see [[String Position]]).

By grouping settings under a theme, a client can predefine the appearance of a recurring cast of Strings — for example the external domains `UI`, `TRANS`, and `SIO` in the elevator scenario — and then apply them to any [[Curtain Diagram]] simply by naming the theme.

### Identifiers
1. Name + Diagram theme

A setting is identified by the String Name it targets together with the Diagram Theme it belongs to, so the same String Name can be set differently in different themes.

### Attributes

#### Name

The name of the [[String]] this setting applies to, such as `UI` in the elevator example.

**Type:** String Name -> Name