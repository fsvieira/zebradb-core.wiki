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


# toString(zebraJsJsonFormat)

It convert a zebrajs json to a human readable string, in the form of input language. 

### Example
```js
session.events.success('success', (branchId) => {
  console.log(toString(session.zvs.getObject(branchId, session.zvs.data.global("query"))));
}
```
