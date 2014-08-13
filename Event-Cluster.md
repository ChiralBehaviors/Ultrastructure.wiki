The Event Cluster is the group of ruleforms that implement workflow
***
## Ruleforms

### Primary Ruleforms
* Job
* Job Chronology
* Protocol
* Meta Protocol
* Status Code
* Status Code Sequencing
* Product Child Sequencing Authorization
* Product Parent Sequencing Authorization
* Product Sibling Sequencing Authorization

### Contextual Ruleforms

* Product
* Agency
* Location
* Attribute
* Unit

## Supporting Ruleforms

* Product Network
* Agency Network
* Location Network
* Attribute Network
* Unit Network

##Job Ruleform

### Primary factors

* Requester - the Agency that requested this job
* Assign To - the Agency assigned to this job
* Service - the service performed by 
* Product - the product produced by this job
* Deliver To - the location to which this product is delivered
* Deliver From - the location from which this product is delivered
* Quantity - the quantity of product delivered
* Quantity Unit - the measurement unit of the quantity of product delivered

### Secondary Factors

* Requester Attribute - the attribute indicated on the Requester of the job's service
* Service Attribute - the attribute indicated on the Service the job is performing
* Product Attribute - the attribute indicated on the Product of the job
* Assign To Attribute - the attribute indicated on the Agency assigned to the job
* Deliver To Attribute - the attribute indicated on the Location to deliver the product
* Deliver From Attribute - the attribute indicated on the Location the product is delivered from

##Job as a State Machine

Jobs are the state machines of the Ultrastructure system.  Each job has a current status.  The status codes for a given service form a state transition diagram.  That is, a given job's status may only move through the allowed transitions 

##Job Creation

All jobs are created by agencies.  The most direct method is some agency inserts a new Job into the system.  In this case, the Job has no parent.

Ultrastructure includes an agency, the Job Animation Software, that deduces jobs from existing jobs.

### Animation Software

The Animation Software agency is driven by state changes in the Ultrastructure database via triggers.  When a job is inserted, or when a Job is updated, the Job Animation software is triggered to produced jobs from the updated or inserted job.  The Animation Software uses the Protocol and Meta Protocol ruleforms to produce new jobs from job state changes in the Ultrastructure system.

#### Job Insert

When a new job is inserted, the Job Animation Software first logs the insertion.  All Jobs are created with the (Unset) status.