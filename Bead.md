A _bead_ is a graphical symbol, often as simple as a labeled rectangle, stacked on a [[Beaded String]].  Our primary use case is the `state` [[Bead Material]] which represents entry and execution of some xUML state.

### Identifiers
1. ID
2. Sequence + String ID - Two Beads may not coexist at the same relative time on the same String.

### Attributes

#### Sequence

Beads are sequenced from the top to bottom of a Beaded String.  The topmost Bead is numbered as 1 
incrementing as we move down.

**Type:** Sequence Number -> Positive Integer

#### Compressed depth

This is the distance from the **Curtain.Rod height** to the Bead center computed such that order is preserved but space between Beads is minimized.

Compressed depth yields a compact, legible diagram but sacrifices the true scale — equal absolute depths no longer line up at equal heights. In contrast, absolute depths yield accurate scale but can leave large empty vertical stretches.

**Type:** Distance

#### Absolute depth

For an xUML sequence diagram this depth is proportional to the duration elapsed since the beginning of the scenario. Since a Bead represents the entry into some state, this is the relative time at which the state was entered. But this is a specific case and we don't use an actual time value since we may not, in fact, be drawing a sequence diagram and the bead may not represent a chronological event.

Instead we simply refer to the distance from the **Curtain.Rod height** to the Bead center.

**Type:** Distance

The relative time at which the activity represented by a Bead occurs on a String chronology.  So this is not an aboslute time like a timestamp. Instead it is a simple chronological ordering.  This happens first, that happens next, etc.

**Type:** Chronological Order -> Ordinal