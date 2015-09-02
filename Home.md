Welcome to the Ultrastructure wiki!
***

Ultrastructure is a theory for the modeling of complex systems.  The Ultrastructure application is an implementation of this theory that provides a compact, incredibly expressive platform for quickly building out applications.

See the [Northwind/Ultrastructure](http://chiralbehaviors.github.io/Northwind/) mash up demo for a quick tour.

## Web Ready
The Ultrastructure platform provides multiple mechanisms for using Ultrastructure as a service.  The latform provides seamless graph GRUD by implementing [Facebook's GraphQL](https://facebook.github.io/graphql/).  Using GraphQL, a single HTTP resource provides CRUD on complicated graphs with ease.

The Ultrastructure platform also provides traditional REST endpoints that provide you with JSON-LD enhanced data.  In addition to REST CRUD, these REST resources also provide complete access to the metadata that defines your system.

## Secure
The Ultrastructure platform provides an intuitive and easy to administer [capability based security model](https://en.wikipedia.org/wiki/Capability-based_security).  This fine grained security model provides type, instance and field level security throughout the system.  Security modeling and administration is done using the same mechanisms and models that are used to model the system security is being applied to.  This makes it easy both to model complex and tricky security models as well as providing an intuitive, easy to administer model for maintaining the system as your security needs change and grow.

## Tiny
The Ultrastructure platform is built on a small schema and code base, and is primarily programmed by data manipulation, not code.  The result is a compact, incredibly stable schema combined with a tiny core code implementation that animates this data.

## Declarative
Ultrastructure theory pushes as much of the programming of a complex system into data, rather than code.  What this means is that building applications in Ultrastructure is almost entirely the manipulation of data in the Ultrastructure platform.

## Complex Systems Modeling
The Ultrastructure platform provides rich, graph oriented modeling that allows you to represent your domain models simply.  The platform not only allows you to quickly implement graph based models, but provides a rich metadata system for describing these models simply and efficiently.

## Dynamic Systems Modeling
The Ultrastructure theory is a process based modeling theory.  The Ultrastructure platform contains a powerful job oriented workflow system that provides the dynamic animation of the data in the system.  This means that the complex data models can be seamlessly animated by compact workflow rules.

## Language Integration
Java language integration is provided via an annotation driven framework.  Developers can create their own interfaces or they can be generated from the metadata in the Ultrastructure platform.  This light touch framework provides a powerful way to leverage the Ultrastructure platform in a simple, natural fashion for Java programmers.

## Sophisticated Querying
The Ultrastructure platform is built on a Java Persistence API (JPA) and thus gains all the sophisticated querying features of the JPA.  The full Ultrastructure object-relational model is expressed in JPA and the full gamut of JPA features are available to the programmer, if required - note that most of the time, no additional queries will be needed, given the nature of Ultrastructure applications.

## Database Independent
The Ultrastructure platform currently runs on PostgreSQL, but can quickly be ported to Oracle and NoSQL stores such as Hyperdex (we require indexing and cross partition consistency).  This means that we can scale from lightweight databases such as in process Apache Derby based systems, to billions of edges database sizes with NoSQL stores.