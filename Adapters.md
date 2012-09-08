Directory of Rivets.js adapters with compatibility tables for common libraries and frameworks.

### Basic

- Backbone.js (models)
- Stapes.js (standard modules)

```javascript
rivets.configure({
  adapter: {
    subscribe: function(obj, keypath, callback) {
      obj.on("change:" + keypath, callback)
    },

    unsubscribe: function(obj, keypath, callback) {
      obj.off("change:" + keypath, callback)
    },

    read: function(obj, keypath) {
      return obj.get(keypath)
    },

    publish: function(obj, keypath, value) {
      obj.set(keypath, value)
    }
  }
})
```