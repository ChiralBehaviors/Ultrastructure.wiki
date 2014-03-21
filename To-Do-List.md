## A list of things to do

* Allow use of (Any) in network inference to simplify inductions that traverse any relationships
* Add case insensitive uniqueness index on attribute.name+type, relationship.name, unit.name
* Add check for maximum depth of a job parent chain to prevent infinite job chains to to the equivalent of recursion of infinite loops in the protocols
* Add column on the job that points to the protocol that created it.
* **(done)** Add a constraint to jobs such that no job can enter into a terminal state until all its children are in a terminal state
* **(done)** Add constraint to ensure that only the initial state of a job can be entered from the unset state.
* Add constraint that checks to see if a state graph has more than one initial state, and throw an error in that case.
* **(done)** Add a constraint to jobs such that no children can be added to a job that is in a terminal state.
* Audit what ruleforms should be immutable
 * Networks (yes)
 * Jobs (yes)
 * Protocols ?
 * etc.
* implement the recursive network delete
* implement the interval aggregation along the interval network
* rationalize the SQL error codes returned from the various stored procedures.  Right now they suck.
* right now we can have multiple initial states.  need to differentiate between them somehow for the user to indicate which one to use. - throw error when building state graph in this case.
