# MongoDB

[Installation](#installation)  
[Basics](#basics)  
[Importing data](#importing-data)  
[NodeJS quickstart](#nodejs-quickstart)

## Installation

```bash
brew update
brew install mongodb

mongod --config /usr/local/etc/mongod.conf # start mongo daemon
```

### MongoDB Compass

[MongoDB Compass](https://www.mongodb.com/products/compass) is the official MongoDB GUI.

## Basics

- MongoDB stores records in *documents*, which are data structures composed of field and value pairs (similar to JSON objects).
- MongoDB stores documents in *collections*. Collections are analogous to tables in relational databases. However a collection does not require its documents to have a schema.
- In MongoDB, documents stored in a collection must have a unique `_id` field that acts as a primary key.

## Importing data

https://docs.mongodb.com/getting-started/node/import-data/

## NodeJS quickstart

http://mongodb.github.io/node-mongodb-native/2.1/

    npm install --save mongodb assert

**index.js**
```js
import { MongoClient } from 'mongodb';
import assert from 'assert';

const mongoDbUrl = 'mongodb://localhost:27017/test';

MongoClient.connect(mongoDbUrl, (err, db) => {
  assert.equal(null, err);
  console.log('Connected to mongodb.');
  db.close();
});
```