The coreclient stores all of its persistent state in sqlite databases. Sqlite is a performant and well-tested database that is the de-facto standard for mobile applications. It is open-source and available for all major plattforms.

# Databases

Upon first startup, the client application creates the client identifier database. Empty at first, this database contains identifiers for all client instances available on the local device. When creating the first client instance, the client's identifier is stored in the client identifier database, before the application creates a separate database with client-specific information and fills it with the initial client data.

# Database schema

Each client database contains the following tables:

- user_creation_state: Partial user/client data as a user/client is registered with the server to ensure that user/client creation can resume even if the application terminates during creation
- own_client_info: Basic information relevant to this client such as the client's client id, as well as the URL of the provider's server
- users: Information specific to individual users (including the user of this client) that the user of this client is aware of such as display names and profile pictures
- contacts: Additional user-level data of users that the owner of this client has a connection with
- conversations: Conversation information such as conversation id, associated MLS group id and conversation picture
- conversation_participation: Pairs of user names and conversation ids that indicate which users participate in which conversation
- conversation_messages: Messages sent and received in each individual conversation
- groups: MLS group specific data indexed by the group id of the individual groups
- group_membership: Data on which clients are members of which groups. This is required in addition to the MLS-based data, as the MLS-based data only contains the members' pseudonyms
- leaf_keys: Private authentication key material of all groups that the client is a member of
- client_credentials: Credentials of all clients that this client is aware of
- as_credentials: AS credentials of all providers that the client is aware of
- qs_verifying_key: The verifying key of the user's own provider's QS
- queue_ratchets: Key material and sequence numbers for the client's AS and QS queues
- randomness_seed: The client's current randomness. Updated and queried whenever the client samples randomness.

# Code conventions

To make changes to the DB schema and individual data types more apparent, each Rust type that is stored in the database has a separate `persistence.rs` file and corresponding module that contains the database logic associated with that type. That file also contains the struct implementation of the `Storable` trait, which in turn contains the table layout for that type.

# Database robustness and integrity

While the properties of an individual data type are typically enforced by Rust. Where possible, properties across all instances of a given (persisted) data type are enforced by sqlite. For example, uniqueness of a struct based on one or more of its fields through the UNIQUE constraint. 

Related tables are typically linked using `FOREIGN KEY` constraints and associated actions, but also through TRIGGER statements, for example to ensure that data stays consistent across multiple tables.