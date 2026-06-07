If the same String names will appear in multiple diagrams, it is convenient to ensure that they are all colored the same way. You can imagine, for example, a series of sequence diagrams all corresponding to the same actors. By predefining a theme, it is easy to set the desired color pattern as each diagram is generated with a single command or parameter.

In the elevator example we want the Strings representing external domains named `UI`, `TRANS`, and `SIO` to use distinct colors. We also want all Threads emanating from each String to match that's String's color. So we define an `elevator` theme that can be set for any Curtain Diagram displaying an elevator scenario involving any or all of those external domains.

### Identifiers
1. Name

### Attributes

#### Name

A descriptive name, such as `elevator` in our example, that makes it easy to map the diagram topic to a common set of colors.

**Type:** String Color Theme Name -> Name