This page describes the concept of a Java Stored Procedure and their use in the ultrastructure core implementation.

##Introduction to Java Stored Procedures

Java stored procedures (JSP) are like any [stored procedure](https://en.wikipedia.org/wiki/Stored_procedure) in the database.  The difference is simply that they are implemented in the Java language.  The ultrastructure implementation uses the PostgreSQL Java stored procedure implementation, [PL/Java](http://pgfoundry.org/projects/pljava/).  Briefly, the model for PL/Java is a single Java VM instance (JVM) for each database session.  This JVM is part of the same process that represents the session, sharing the memory space of the PostgreSQL session process.  Calling from SQL to the JVM is simply a procedure call that involves no context switching.  Likewise, calling from Java to SQL is a procedure call, involving no context switching.  Please read the documentation for PL/Java for more information.

##Use of Java Stored Procedures in Ultrastructure

The ultrastructure implementation makes heavy use of JSP in the core system.  This allows ultrastructure to take advantage of a highly advanced object oriented language in the implementation of the [animation procedures](https://github.com/Hellblazer/Ultrastructure/wiki/Animation-Procedures).  This allows the ultrastructure implementation to share a significant amount of code that runs both inside the database - as stored procedure - and code that runs in the middle tier. 

