Describes the network inference and graph maintenance process.
***

## Inference Rules
if (a r b AND b r2 c) -> (a R c)

## Inference State
For a network edge, we keep track of the inference rule that generated the edge as well as the (inserted) network edge that derived (triggered) the inference - the "inferredFrom" in the Network.

## Network Inference (Edge Insert)

Do a recursive query, inferring all edges from the inserted edge.  Inferred edges track the inference rule, and the edge that triggered it's inference.  If the edge that derived the inference is, itself derived 

## Node Deletion
## Edge Deletion