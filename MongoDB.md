# MongoDB

[Installation](#installation)  
[Basics](#basics)  
[Importing data](#importing-data)  
[NodeJS quickstart](#nodejs-quickstart)

## Installation

```bash
brew update
brew install mongodb

mkdir -p /data/db # create default data directory

mongod # start mongo daemon
```

## Basics

- MongoDB stores records in *documents*, which are data structures composed of field and value pairs (similar to JSON objects).
- MongoDB stores documents in *collections*. Collections are analogous to tables in relational databases. However a collection does not require its documents to have a schema.
- In MongoDB, documents stored in a collection must have a unique `_id` field that acts as a primary key.

## Importing data

https://docs.mongodb.com/getting-started/node/import-data/

## NodeJS quickstart
