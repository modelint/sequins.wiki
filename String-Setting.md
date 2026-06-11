A String Setting predefines one aspect of how a named [[String]] should be rendered under a given [[Diagram Theme]]. A setting either fixes the String's color (see [[String Color]]) or governs where it appears (see [[String Appearance]]).

By grouping settings under a theme, a client can predefine the appearance of a recurring cast of Strings — for example the external domains `UI`, `TRANS`, and `SIO` in the elevator scenario — and then apply them to any [[Curtain Diagram]] simply by naming the theme.

### Identifiers
1. Name + Diagram theme + Setting

A setting is identified by the String Name it targets, the Diagram Theme it belongs to, and which aspect (`Setting`) it controls. Because `Setting` participates in the identifier, the same String Name within the same theme can be both colored **and** given an appearance — those are two distinct String Settings (one `color`, one `appearance`) — while each individual String Setting remains exactly one kind (see [[R23]]).

### Attributes

#### Name

The name of the [[String]] this setting applies to, such as `UI` in the elevator example.

**Type:** String Name -> Name

#### Setting

Which aspect of the String this setting controls: `color` or `appearance`. This value also serves as the subtype discriminator for [[R23]] and must agree with the setting's kind (see the constraint on [[R23]]).

**Type:** Color_Appearance