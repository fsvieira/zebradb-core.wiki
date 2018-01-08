# Zebrajs API

When you import zebrajs module, you can access to: Session (class), toString (function) and Events (class)

## Example
```js
const {Session, toString, Events} = require("zebrajs");
```

The Session is the most important part of zebrajs, as it starts a new processing session. The following sections
describes how the imported classes and functions.

# Session

Session class creates a new zebrajs environment to start processing multiple definitions and queries.

## Session()

### Example:
```js
  const {Session} = require("zebrajs");
  const session = new Session();
```

## Session({Options})

Session can be created with a options object, that may include the following optional parameters:
 * events, a Event object, if none is provided than a new Event object is created.
 * readFile, a function that receives a filename as parameter and return a promise that will resolve to the content of that filename. This function is called when a file is included on zebrajs language. 
 * {settings}
   * depth, the max depth allowed to find a solution, if none is provided that the there is no restriction to 
the depth of branches created to find a solution.

## Example
```js
  const session = new Session({
    events: new Events(),
    readFile: (filename) => {
      return new Promise((resolve, reject) {
          // read file from disk
          fs.readFile(filename, resolve);
      });
    },
    settings: {
      depth: 100
    }
  });
```

## session.add({value: ZebrajsLanguageString})

After Session is created add is used to start processing, add receives an object with a value field containing a string in the format of zebrajs language.

## Example
```js
  session.add("(blue yellow) (yellow blue) ?('x 'y)");
```

## session.zvs (zebra version system)

(TODO)

# Events

A simple class to manage and fire events.

### Example
```js
  const {Events} = require("zebrajs");
  const events = new Events();
```

## on(eventName, callback)
   
   Set callback to fire when an event (eventName) occurs.

### Example
```js
   events.on("myEvent", (value) => {... my event handler ...});
```


## off(eventName, callback)

Removes a callback from the events list of eventName.

### Example
```js
   events.off("myEvent", myEventCallback);
```

## trigger(eventName, value)

Triggers an event with eventName and calls all its events listenner with the provided value.

### Example

```js
   events.trigger("myEvent", myEventCallback);
```

# Zebrajs Events

The Session object trigger and makes available the following events.

## query-start 

Query start event is fired when the root branch of query processing is created, the id of that branch 
is passed to the event handler function.

### Example
```js
session.events.on("query-start", (queryBranchId) => {... code ...}
```
## success

Success event is fired when a successfully query solution is found, the successfully branch id is passed
to the event handler function.

### Example
```js
session.events.on("success", (branchId) => {
    // get the query branch id,
    const queryBranchId = session.zvs.getObject(branchId, session.zvs.data.global("queryBranchId")).data;
    ... more code ...
}
```

## track

The track event is fired for all branches that are created to solve a query, the value passed to the event handler includes the tracking id that corresponds to the root query branch id (id), and the number of still active (actives) branches for that query.

### Example
```js
session.events.on("track", ({id: queryBranchId, actives}) => {
  ... code ...
}
```

## error
  The error event is fired when there is a error, the reason is passed as a string to the event handler.

### Example
```js
session.events.on("error", (error) => {
  ... code ...
}
```

## halt

The halt event is fired when there is nothing more to be processed, the session does not close after this event
and you can still send more definitions/queries to be processed. 

### Example
```js
session.events.on("error", (error) => {
  ... code ...
}
```

# toString(zebraJsJsonFormat)

It convert a zebrajs json to a human readable string, in the form of input language. 

### Example
```js
session.events.success('success', (branchId) => {
  console.log(toString(session.zvs.getObject(branchId, session.zvs.data.global("query"))));
}
```
