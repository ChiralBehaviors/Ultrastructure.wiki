This page describes the Phantasm data and behavior modeling system provided by the Ultrastructure platform.  

## Phantasm - Ultrastructure as a Platform

Phantasm is a simple, elegant way to model complex, multi faceted systems in Ultrastructure.  The Phantasm model is based on a graph data and query model that provides an aspect oriented view of complex systems.

Phantasm solves a particular problem in the Ultrastructure ecosphere, namely how to present the underlying Ultrastructure model as a usable API.  Phantasm is largely concerned with graph relationships, however a natural interpretation of the Phantasm model is isomorphic to mainstream object oriented models.  The Phantasm data model combined with animating code (in any language) provides a quite compelling programming model.  This model is simple and maps quite easily to how people intuitively model the systems they're interested in.

As such, Phantasm provides the primary API interface model into the Ultrastructure Platform.

## Phantasm Data Model

From the 10K level, Phantasm provides the ability to add aspect defined state to an existential ruleform instance - e.g. a Product, Agency, etc. row.  This aspect defined state is represented in the workspace by the Facet declarations.  In the [workspace dsl](https://github.com/ChiralBehaviors/Ultrastructure/wiki/Workspace-DSL) each of the [existential ruleform types]() can define facets.  These facets provide the data and relationship constraints that correspond to a Type in object oriented languages.

## Facets and Classifications

Ultrastructure provides a rich set of ruleforms that describe authorized relationships between other ruleforms.  In the Ultrastructure model, we use NetworkRuleforms to define homogenous graphs within an existential type.  US also has attribute authorizations with allow us to define authorized attributes that are associated with an existential entity when it is classified by a relationship to a parent entity.  This can be used as a classification.  For example, we can say that if a Product "is-a" "Computer" that product instance should have the "price" and "discount" attributes.

Classification of attributes provides US with a "view" into a complex entity.  Although a given product may in fact be a computer, it may also be classified as a depreciable asset.  When viewed through the classification of a computer, the attributes may well be disjoint from the attributes viewed through the classification as a depreciable asset.  Classifications are thus state facets of a larger whole.

## Phantasm APIs

The Ultrastructure platform provides three kinds of APIs for the Phantasm model:

* Phantasm.Java
* Phantasm.JSON-LD
* Phantasm.GraphQL

### Phantasm.Java

[Phantasm.Java]() is an annotation based framework for binding Java object into the Phantasm facet model.  For each Phantasm facet, a Java interface may be generated that can by used at runtime to provide a fully functional Java API for interacting with Phantasms as if they were Java Objects.  While these interfaces can be hand crafted, these are invariably generated from either the workspace dsl or the facet data itself.

### Phantasm.JSON-LD

[Phantasm.JSON-LD]() is a self describing REST based API for interacting with the entire Ultrastructure system, not simply the Phantasm model Ultrastructure provides to end developers of the system.  [JSON-LD](http://json-ld.org) provides the typing system for Ultrastructure as well.  JSON-LD is convertible to RDF, and provides not only the metadata API for the Ultrastructure platform, but a REST resource API for the Phantasm model.

### Phantasm.GraphQL

[Phantasm.GraphQ]()L provides a workspace oriented [GraphQL API]().  The [GraphQL types]() are dynamically generated (and cached, naturally) from the Phantasm facets defined in [Ultrastructure Workspaces]()