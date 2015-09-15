This page describes the Phantasm data and behavior modeling system provided by Ultrastructure.  

## Phantasm 

Phantasm is a simple, elegant way to model complex, multi faceted systems in Ultrastructure.  The Phantasm model is a graph data and query model that provides an aspect oriented data modeling view of complex systems.

Phantasm solves a particular problem in the Ultrastructure ecosphere, namely how to present the Ultrastructure system model as an API.  Phantasm is largely concerned with graph relationships, but as a natural interpretation of the model is quite object oriented, the Phantasm data model combined with animating code (in any language) provides a quite compelling programming model.

## Phantasm Data Model

Phantasm provides the ability to add aspect defined state to an existential ruleform instance - e.g. a Product, Agency, etc. row.  This aspect defined state is represented in the workspace by the Facet declarations.  In the [workspace dsl](https://github.com/ChiralBehaviors/Ultrastructure/wiki/Workspace-DSL) each of the [existential ruleform types]() can define facets.  These facets provide the data

## Facets and Classifications

Ultrastructure provides a rich set of ruleforms that describe authorized relationships between other ruleforms.  In the Ultrastructure model, we use NetworkRuleforms to define homogenous graphs within an existential type.  US also has attribute authorizations with allow us to define authorized attributes that are associated with an existential entity when it is classified by a relationship to a parent entity.  This can be used as a classification.  For example, we can say that if a Product "is-a" "Computer" that product instance should have the "price" and "discount" attributes.

Classification of attributes provides US with a "view" into a complex entity.  Although a given product may in fact be a computer, it may also be classified as a depreciable asset.  When viewed through the classification of a computer, the attributes may well be disjoint from the attributes viewed through the classification as a depreciable asset.  Classifications are thus state facets of a larger whole.
 