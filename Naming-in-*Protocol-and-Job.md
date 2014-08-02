## Problem statement

Job is both the input and the output of protocol animation.  We transform job columns using inference relationships determined by the meta protocol to select protocols.  Selected protocols generate child jobs.  Given the dual role of Protocol, how should we name the extra columns used in generating child jobs.  Also in question is how identically named columns shared between job and protocol be interpreted.  Meta protocols have a similar issue in that meta protocols are selected by the job's service but also contains a relationship to transform that service.

## Proposal

In the protocol animation, the job's columns are used to match protocols.  Consequently, to avoid ambiguity, the protocol columns used to match the job should be identically named.  The columns used to generate the child job will be prefixed with _child_ - i.e. _childService_, _childProduct_.

For the meta protocol, the column _service_ is the product matching the job's _service_.  The relationship transform of the service is named _service_type_.  The remaining column names for the transforms will match the corresponding column name on the protocol and job.