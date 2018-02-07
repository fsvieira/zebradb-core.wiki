# Zebradb-core API

When you import zebrajs module, you can access Z and toString

## Example
```js
const {Z, toString} = require("zebrajs");
```

## Example
```js
  console.log(toString({type: 'constant', data: "1"}));
```

# Z
  The Z object contains all methods to create and manage your zebra database.

# Z.create(dbname, options)
 * dbname, the database name to be created, 
 * Options, (ex. {settings: {depth: 10}})
   * {settings}
     * depth, the max depth allowed to find a solution, if none is provided that the there is no restriction to 
the depth of branches created to find a solution.

 Returns a promise that resolves with a database name or rejects with the failing reason. If a database alredy 
exists with the same dbname than it will be rejected.

# Z.connect(dbname)
 Connects with a database with the name dbname. 

 Returns a promise that resolves with a database connection object or rejects with the failing reason. 

# Z.remove(dbname)
 Removes the database with dbname.

 Returns a promise 

# Z.list()
 List all databases available.

# db.create ({id, description, definitions})

Creates a new set of definitions on the db.

 * db, connection object from Z.connection method,
 * id, a id string to identify the definitions, (ex. "natural numbers" or "nat.z"),
 * description, what does this set of definitions define,
 * definitions, a string on zebra language format containing the definitions.

 Return a promise, on success return the db object as argument, on error rejects with reason as argument.

### Example
```js
  db.create(
        "natural numbers",
        "Peanno alike natural numbers",
        "(nat 0) (nat (nat 'x))"
    )
    .then(
       db => db.query("(nat 0)", n => console.log(JSON.stringify(n)))
    )
``` 

# db.query(query, callback)

 * db, connection object from Z.connection method,
 * query, a string on zebra language containing the query,
 * callback, for every result found it will call the provided callback with the result as a zebra JSON format, 

 Return a promise, on success resolves with the db object as argument, on error rejects with reason as argument.

 Note: When we do a query we should make sure that all definitions are successfully created on database.

### Example
```js
  db.query("?(do it 'x)", (json) => console.log(JSON.stringify(json))
```

# toString(zebraJsJsonFormat)

It convert a zebrajs json to a human readable string, in the form of input language. 

### Example
```js
   db.query("?(blue)", (json) => console.log(toString(json)))
```
