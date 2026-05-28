The motivation for this domain is to provide a text based layout cueing system for Shlaer-Mellor Executable UML sequence diagrams.

This layout system should be compatible with UML / SysML v2 sequence diagrams with a key feature: states are integrated into most of the vertical lifelines.

In Shlaer-Mellor Executable UML (xUML), we use sequence diagrams primarily to illustrate a scenario that could occur while the core models (class/state/activity) are execution.  Sometimes we draw this to test an existing set of models and sometimes we draw them to imagine what might happen if such models existed (prior to completing the models).

For our purposes we want to show the state of some instance's lifeline when a signal is emitted.  We also want to show the transition from one state to another as a consequence of a signal arrival.

The [Flatland](https://github.com/modelint/flatland/wiki) diagram generator provides a spreadsheet metaphor layout cueing system for diagram types consisting of nodes and straight or 90 degree bending connections.  That's what we use to generate our class, state, domain, and class collaboration diagrams.

But the geometry of sequence diagrams aren't well suited to the spreadsheet metaphor. So we need something else.

It appears that a beaded curtain metaphor best describes the overall geometry of sequence and possibly similar diagram types.

Visualize a left to right series of [[String]]s hanging down where each string adorned by various types of [[Bead]]s.

Each actor's lifeline is drawn as a string with the states represented as beads.

We can push the metaphor a bit and imagine [[Thread]]s running horizontally connecting from one string or bead to another to express sequence diagram interactions.

Finally we can define [[Knot]]s to secure each thread on one end with a sliding grasp on the opposite end so that the diagram can easily adjust as more beads are added and moved around.

The knots serve the same purpose as Flatland [Anchored Stems](https://github.com/modelint/flatland-model-diagram-editor/wiki/binary-connectors) (connection points on a node)

Describing the layout of a sequence diagram might seem a bit weird without using terms like actor, lifeline, message, etc. But our bead curtain semantics separates the two concerns (Sequence Diagram) and (Diagram Layout Geometry) so that we can adapt more readily to both variations in sequence diagramming standards and unrelated diagram types that share the same hanging string geometry.
