Generating the elements to put into the levels:

The objects chosen to be put into the levels are chosen randomly, in the class ElementsToPlace.java.

Putting the elements on the screen:

Our B&B algorithm guides the task of choosing the coordinates of the set of elements on the screen. The code that implements the B&B algorithm is given in the method depthSearchBBHeuristic from the class GraphBuilder.java. The heuristic function that guides the search is given by the method validationPruningVerticalHeuristic or the method validationPruningAllHeuristic from the class GraphBuilder.java (the first one should be used if we want to use "The Vertical Symmetry Function" as objective function and the second should be used if we want to use "The All Symmetries Function" as objective function). "The Vertical Symmetry Function" is calculated in the method verticalSymmetry and "The All Symmetries Function" is calculated in the method allSymetry, from the class GraphBuilder.java.

IMPORTANT: This documentation will be improved!