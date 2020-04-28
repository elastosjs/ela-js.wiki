## Key Features for Beta

* Cache `InsertVal` events with thegraph.com or another tool for WHERE queries
* Check for schema on row insert
* Add `ethAddress` whitelist for GSN, controlled by owner/delegate
* Add parallel transactions for inserts with different nonces

### Minor Features

* Add a `isConnected` flag, the connection should return a promise which resolves to true or false and sets the flag