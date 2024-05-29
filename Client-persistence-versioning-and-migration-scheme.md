The coreclient stores all of its persistent state in sqlite databases. One database (DB) contains information on the clients set up on the system. Additionally, there is one DB per such client.

Since the format of the individual pieces of data stored in the DB, as well as the schema of the DB itself can change, each database, as well as the code that is creating or modifying it is versioned. 

The version of the code is stored as a `const u32` which MUST be updated whenever the format of a piece of stored data, or the schema of the database is changed in a way that is not backwards compatible.

The version of the database is stored in a dedicated table. The layout of that table MUST remain backwards compatible. Newly created databases are created with the version of the code that created it.

Whenever a PR to `main` causes the schema of the database or the stored data format to change, the version of the code MUST be incremented by one in the same PR. That PR MUST also add a migration routine that migrates the schema of the database, as well as the data within from the previous version to the new one. That migration routine MUST also increment the version of the database by one.

Whenever the clients establishes a connection with a DB, it first checks if the version of the DB matches that of the code. 

If the DB version is higher than that of the code, the client does not proceed and signals to the user to update the application first.

If the DB version is lower than that of the code, the code executes the migration routine corresponding to the version of the DB. This step is repeated until the DB version is the same as the code version.

If DB version and code version align, the client can continue using the established connection.