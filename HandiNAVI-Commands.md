[HandiNAVI]() provides a number of commands for administering your Ultrastructure instance.  These are command line tools that are invoked by running the HandiNAVI executable jar file.  It is assumed by the commands that you are running in an environment with the JDBC_URL system environment variable correctly set to your PostgreSQL database instance.

## Running HandiNAVI Commands

Commands are invoked by executing the HandiNAVI jar:

    java -jar navi.jar <command> <args...>

## Command Help

Running the HandiNAVI jar without arguments will provide top level help on all available commands.  You may then use the help facilities for detailed help on any command

## Bootstrap Command

The _bootstrap_ command will initial the Ultrastructure instance into the PostrgreSQL database.  This is used to load the Ultrastructure schemas and bootstrap the kernel workspace of the instance.  

This command is idempotent in that you can only initialize the instance once.  The bootstrap will also apply any incremental schema changes that may need to be applied periodically as the system evolves.

## Clear Command

The _clear_ command will drop the Ultrastructure schemas from the PostgreSQL database.  All data is dropped.

## Snap Command

The _snap_ command creates a snapshot of the Ultrastructure instance data not present in workspaces.

## Load Command

The _load_ command will load workspace snapshots into the Ultrastructure instance.

## Load Snap Command

The _load-snap_ command will load a state snapshot into the Ultrastructure instance

## Manifest Command

The _manifest_ command will manifest a workspace in the Ultrastructure instance given a workspace DSL
