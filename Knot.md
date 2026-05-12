To determine the location of a Thread when a diagram is being edited, resized, or having its elements shuffled around requires some fixed anchor point. There are two places where the user may fix one end of a Thread while the opposite end can slide freely up and down. One choice is the side of a Bead and the other is the gap between two Beads.

### Identifiers
1. ID

### Attributes

#### Offset

A relative spacing is established using a similar method for both bead sides and bead gaps. The default value 0 refers to the center in both cases. We can evenly divide the the available distance into as many increments as possible without violating the minimum thread separation defined by the Layout.  Each offset value then is the number of increments past the center point going up or down. For example, 2 means two notches above the center while -2 means 2 notches below.

It will not be possible to reduce the height of a Bead or gap between Beads where Knots have been established beyond the point where the Thread heights would overlap. In other words, you cannot squash Threads so close together that they overlap one another.

**Type:** Offset Increment -> Integer