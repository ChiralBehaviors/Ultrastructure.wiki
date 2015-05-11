This page describes the Phantasm system in Ultrastructure.  Phantasm is a simple, elegant way to integrate complex, multi faceted systems modeled in Ultrastructure into your favorite programming language.  Currently, the state - ultrastructure - model is driven by Java annotations, but you can add behavior in any language the JVM supports.

## Prerequisite Concepts

[Existential Ruleforms](https://github.com/ChiralBehaviors/Ultrastructure/wiki/Existential-Ruleforms) - Phantasms are modeled on the existential entity ruleforms.

[Network Ruleforms](https://github.com/ChiralBehaviors/Ultrastructure/wiki/Network-Ruleforms) - Phantasm represents constrained existential network graphs as Java interfaces.

[Existential Entity Facets](https://github.com/ChiralBehaviors/Ultrastructure/wiki/Existential-Entity-Facets) - central to Phantasm framework for primitive declaration and graph constraints.

## Problem Statement

Phantasm solves a particular problem in the Ultrastructure ecosphere, namely how to integrate Ultrastructure system models into a programming language.  The problem with language integration is the seamless part.  That is, how can we do the least work by leveraging the language features to represent our model with a natural expression in that language.

Java is a strongly typed language that provides sophisticated runtime processing facilities for reflection and proxying.  What we would like is a way to express the various primitive state and graph constraints as well as other inter entity authorizations in natural (natural enough, at least) Java idioms that allow modeling of the aspect oriented models that ultrastructure allows us to develop.

## Phantasm Model

Simply put, phantasm provides the ability to add aspect oriented behavior to an existential ruleform instance - e.g. a Product, Agency, etc. row.

Phantasms represent one or more [facets](https://github.com/ChiralBehaviors/Ultrastructure/wiki/Existential-Entity-Facets) of a given ruleform instance.  Different phantasm representations may combine different facets of the existential ruleform.

The Phantasm model is presented to the Java programmer as an annotations and interface framework.  A common super interface, Phantasm marks this interface (or sub interfaces) as a Phantasm.  Phantasms may have multiple @State facets.  Programmers add the @State annotation to indicate the Ultrastructure network classification constraints for this class of Phantasms.  These classifications determine the attributes that an existential entity may have when classified as such.

When new instances of the Phantasm are created, the underlying product ruleform is classified according to the declarations of the @State annotation for the Phantasm.  When existing instances are retrieved from the underlying database, the classifications declared in the @State annotation are validated against this instance.  If the Ruleform isn't classified correctly, we throw a ClassCastException (in Java.

The programmer can define getters and setters of authorized attributes for the @State facets.  Arrays, Lists and Mapped primitive attributes are provided.  Network relationships are modeled by adding @Edge to a method to indicate network traversal within the existential entity network that the Phantasm instance is a part of.  Programmers can add Java 1.8 default methods to add behavior to the Phantasm.

The result is that you have a Java model that looks an awful lot like a class, has instance variables that can be other Phantasms or primitive types.  These Phantasms can also be combined to get multifaceted views and behavior in a natural fashion for Java programmers.  Aspect oriented data and relationship modeling for free ;)

## Facets and Classifications

Ultrastructure provides a rich set of ruleforms that describe authorized relationships between other ruleforms.  In the Ultrastructure model, we use NetworkRuleforms to define homogenous graphs within an existential type.  US also has attribute authorizations with allow us to define authorized attributes that are associated with an existential entity when it is classified by a relationship to a parent entity.  This can be used as a classification.  For example, we can say that if a Product "is-a" "Computer" that product instance should have the "price" and "discount" attributes.

Classification of attributes provides US with a "view" into a complex entity.  Although a given product may in fact be a computer, it may also be classified as a depreciable asset.  When viewed through the classification of a computer, the attributes may well be disjoint from the attributes viewed through the classification as a depreciable asset.  Classifications are thus state facets of a larger whole.

## Modeling of Facets in Java

Phantasm models the state facets in Java using interfaces.  A Phantasm extends the Phantasm interface and the generic type classifies the phantasm as a Phantasm for the existential ruleform type, classified by the @State annotations.
 