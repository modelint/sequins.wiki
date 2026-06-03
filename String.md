[[images/string-10.png]]

### Identifiers
1. ID
2. Position

### Attributes

#### ID

A unique value like <S1>, <S2> ...

**Type:** String ID -> Nominal

#### Position

A relative location within the Diagram with the leftmost being 1 and incrementing rightward.

**Type:** String Position -> Ordinal

#### X

The absolute horizontal distance from the left edge of the diagram (not the Canvas) to the String.

**Type:** Distance

#### Y top

The absolute vertical distance from the top edge of the diagram (not the Canvas) to the String.  For Strings that are not bounded, this value should coincide with the bottom of the **Canvas.String top gutter**.

**Type:** Distance

#### Y bottom

The vertical distance from **Y top** to the bottom of the String. This value should be the same for all unbounded Strings and coincide with the top of the *Canvas.String bottom cutter**.

**Type:** Distance