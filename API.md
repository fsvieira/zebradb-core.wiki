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

## 

## Session({Options})

 (TODO)

# Events

A simple class to manage and fire events.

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

```js
   events.trigger("myEvent", myEventCallback);
```
