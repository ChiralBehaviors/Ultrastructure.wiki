This page describes the HandiNAVI Dropwizard application the presents Ultrastructure as a service.

## HandiNAVI

HandiNAVI is the class name of our [Dropwizard application](http://www.dropwizard.io/).  This is a single jar, ops friendly REST service that implements the API to Ultrastructure via [GraphQL](https://facebook.github.io/graphql/) [JSON-LD REST](http://json-ld.org/) resources.

## What's Included

[Phantasm GraphQL API](https://github.com/ChiralBehaviors/Ultrastructure/wiki/Ultrastructure-GraphQL-API)

## Quick Start

### Server.yml

You will need to create one piece of configuration, which is the YAML file that describes how to connect to your database.  Minimally, this file includes:

    auth: NULL  # don't try to authenticate connections
    
    # how we talk to the DB
    jpa:    
      persistenceUnit: CoRE # don't change, this is ours
      properties: 
          javax.persistence.jdbc.user: ${db.login}
          javax.persistence.jdbc.password: ${db.password}
          javax.persistence.jdbc.url: jdbc:postgresql://${db.server}:${db.port}/${db.database}
          javax.persistence.jdbc.driver: org.postgresql.Driver 

The example above is written using Maven ${replacement.variable} style.  The five required parameters are:

1. db.login
2. db.password
3. db.server
4. db.port
5. db.database

### HandiNAVI Process Launch

Once you have the server.yml file created, you can launch the HandiNAVI process using the following java command:

    java -jar navi-2.0.0-SNAPSHOT-phat.jar -server server.yml // TODO add link when navi module is merged

The navi-phat.jar is the devops friendly java JAR file that contains everything you need to run the HandiNAVI process, except for the database and the server.yml file that tells HandiNAVI how to connect to that database.


