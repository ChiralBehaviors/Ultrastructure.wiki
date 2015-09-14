This page describes the HandiNAVI Dropwizard application the presents Ultrastructure as a service.

## HandiNAVI

HandiNAVI is the class name of our [Dropwizard application](http://www.dropwizard.io/).  This is a single jar, ops friendly REST service that implements the API to Ultrastructure via [GraphQL](https://facebook.github.io/graphql/) [JSON-LD REST](http://json-ld.org/) resources.  

## Quick Start

### Server.yml

    auth: NULL
    
    jpa:
      persistenceUnit: CoRE
      properties: 
        javax.persistence.jdbc.user: ${db.login}
        javax.persistence.jdbc.password: ${db.password}
        javax.persistence.jdbc.url: jdbc:postgresql://${db.server}:${db.port}/${db.database}
        javax.persistence.jdbc.driver: org.postgresql.Driver 
