The network ruleforms in Ultrastructure allow arbitrary graphs between the same existential entity type.  We can use networks to provide _classification_ of existential entities.  For example, let's say we have some Products. One of these Products can stand for the classification of all Thing1's - i.e. a particular product row which represents the "Thing1" classification.

We can create a new instance of a Product and then create a network edge from this new instance with the relationship "is-a".  The new instance is now "classified" as being a Thing1.  This classification relationship is used by Ultrastructure to deduce that attributes - primitive state - are allowed by this classification.

We call these classifying relationships _Facets_.  Ultrastructure provides both state and entity relationship constraints in the form of a NetworkAuthorization.  For state constraints, the classification relationship, combined with the classifier form a network test we can apply to any given existential entity.

## A State Facet Example
Continuing this example, to create a state facet for products classified as Thing1's, we would first create a NetworkAuthorization that represents this classification:

    Relationship isA = kernel.getIsA();
    Product thing1 = new Product("Thing 1", "The essence of things");
    NetworkAuthorization na = new NetworkAuthorization(isA, thing1);

This network authorization can then be used to create the AuthorizedAttributes we need to declare the facet's primitive state.

    Attribute urlAttribute = new Attribute("url", "the canonical representation of the URL", ValueTypes.String);
    ProductAttributeAuthorization url = new ProductAttributeAuthorization(na, urlAttribute);

## State Classification Via Facets

State facets are a way to determine what, if any, primitive attributes should be associated with a particular existential entity, in a particular relationship to another entity of the same kind - a classification.  This set of authorized attributes that correspond to the classification is called a Facet of the existential entity.  

Note that an existential entity instance may be multiply classified.  The attributes are not rows on the entities themselves, rather they are independent ruleforms that associate value with attribute and existential ruleform.  Facets may be added or removed at will and do not disrupt the behavior of those relying on other facets.

## NetworkAuthorizations as Relationship Constraints

NetworkAuthorizations may also be used to constrain relationships between ruleforms.  Continuing with the Thing1 example, say we now have the classification "is-a" "Thing 2".  And now we'd like to make network relationships between instances of Thing 1 and 2.  The NetworkAuthorization allows us to express that as:

    Product thing2 = ...
    Relationship hasA = ...
    NetworkAuthorization na = new NetworkAuthorization(isA, thing1, hasA, isA, thing2);

In english, this ruleform states that if a product is-a Thing 1, then it "has-a" "Thing 2".  We can also express cardinality of this relationship:


    NetworkAuthorization na = new NetworkAuthorization(isA, thing1, hasA, N, isA, thing2);

This is a rule that authorizes N immediate children of thing1 via the hasA relationship to product instances classified as thing2.