The server stores its data in a PostgeSQL database that the server connects with via the (local) network.

# Data overview

The server is conceptually split into authentication service (AS), delivery service (DS) and queuing service (QS). The data for each of these services is independent and the corresponding database tables are not linked in any way.

## AS data

- User records
  - User name
  - OPAQUE server registration
- Client records
  - Client ID
  - Queue ratchet key material
  - Activity time
  - Client credential
  - Token allowance
- Connection packages
  - Client ID
  - Connection package
- Client queues
  - Client ID
  - Queue messages
- AS credentials
  - AS credential
  - AS credential signing key
- AS intermediate credentials
  - AS intermediate Credential
  - AS intermediate Credential signing key
- Revoked (intermediate) AS credentials
  - Credential Fingerprint
- Privacy Pass key material
  - Privacy Pass public key
  - Privacy Pass private key

# DS data

- Own domain
- Group IDs
  - Reserved group IDs
- Group states
  - Encrypted group state
  - Activity time
  - Deleted queue IDs

# QS data

- User record
  - User ID
  - User verifying key
  - Friendship token
- Client record
  - Client ID
  - User ID
  - Encrypted push token (optional)
  - Queue ratchet key material
  - Client verifying key
  - Activity time
- Add packages
  - Client ID
  - Encrypted Add packages
-  Client queues
  - Client ID
  - Queue messages
- QS auth key material
  - Signature public key
  - Signature private key
- QS configuration