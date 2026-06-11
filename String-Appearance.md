A kind of [[String Setting]] that governs where a named [[String]] appears on the diagram under a [[Diagram Theme]].

Unlike a single fixed placement, a String Appearance may occupy **several** [[String Position]]s (see [[R25]]). This lets the same actor lifeline be drawn in more than one place — for example `UI` on both the far left and the far right of an elevator diagram. Spreading one String across multiple positions reduces horizontal [[Thread]]/String crossings when an actor has many interactions.

### Identifiers
1. Name + Setting + Diagram theme

Inherited from [[String Setting]]: the targeted String Name, the discriminator (`Setting` = `appearance`, of type `Color_Appearance`, for this subtype), and the owning [[Diagram Theme]].

### Attributes

No non-referential attributes. The individual placements — boundary and offset — live on the [[String Position]]s this appearance occupies.