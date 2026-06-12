A Thread that originates from a [[Bead]] is attached to that Bead with a fixed knot. So as the Bead moves up and down, the Thread moves with it.

The originating Bead is recorded by [[R26]]. Because the Thread is tied to that Bead, it takes its depth from the Bead and does not specify a depth of its own (contrast [[Thread from Bare String]]).

### Identifiers
1. ID

### Attributes

#### Fixed knot

Relative spacing is established along each side of a Bead. The default value `0` refers to the center in both cases. We can evenly divide the available distance into as many increments as possible without violating the minimum thread separation defined by the Layout.  Each offset value then is the number of increments past the center point going up or down. For example, `2` means two notches above the center while `-2` means `2` notches below.

It will not be possible to reduce the height of a Bead or gap between Beads where fixed knot positions have been established beyond the point where the Thread heights would overlap. In other words, you cannot squash Threads so close together that they overlap one another.

**Type:** Knot Position -> Integer