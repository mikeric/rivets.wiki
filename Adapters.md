Directory of Rivets.js adapters with compatibility tables for common libraries and frameworks.

* <a href="#backbone">Backbone.js / Stapes.js</a>
* <a href="#backbone-relational">Backbone.js with relational support</a>
* <a href="#can">CanJS</a>
* <a href="#iota">Iota</a>
* <a href="#watch">Watch.js</a>
* <a href="#yui">YUI</a>

<h3 id="backbone">Backbone.js models / Stapes.js</h3>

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

<h3 id="backbone-relational">Backbone.js models with (partial) support for backbone-relational</h3>

 * https://github.com/azproduction/rivets-backbone-adapter (It supports rivets 0.6.5+)
 * https://github.com/BBWeb/RBR/blob/master/rivets-backbone.js

<h3 id="can">CanJS</h3>

```javascript
rivets.configure({
  adapter: {
    subscribe: function(obj, keypath, callback) {
      obj.bind('change', function(ev, attr, how, newVal, oldVal) {
        callback(newVal)
      })
    },
    unsubscribe: function(obj, keypath, callback) {
      obj.unbind('change', callback)
    },
    read: function(obj, keypath) {
      return obj.attr(keypath)
    },
    publish: function(obj, keypath, value) {
      obj.attr(keypath, value)
    }
  }
})
```

<h3 id="iota">Iota Observable</h3>

https://github.com/helgoboss/rivets-iota-observable-adapter

<h3 id="watch">Watch.js</h3>

```javascript
rivets.configure({
  adapter: {
    subscribe: function(obj, keypath, callback) {
      watch(obj, keypath, callback)
    },
    unsubscribe: function(obj, keypath, callback) {
      unwatch(obj, keypath, callback)
    },
    read: function(obj, keypath) {
      return obj[keypath]
    },
    publish: function(obj, keypath, value) {
      obj[keypath] = value
    }
  }
})
```

<h3 id="yui">YUI</h3>

Rivets adapter for Y.Model.

CoffeeScript:
```coffeescript
rivets.adapters[':'] =

  subscribe: (obj, keypath, callback) ->
    obj.afterHandle = obj.after(keypath + 'Change', callback)

  unsubscribe: (obj, keypath, callback) ->
    obj.afterHandle?.detach()

  read: (obj, keypath) ->
    obj.get(keypath)

  publish: (obj, keypath, value) ->
    obj.set(keypath, value)
```

JavaScript:
```javascript
rivets.adapters[':'] = {                                            
  subscribe: function(obj, keypath, callback) {                     
    return obj.afterHandle = obj.after(keypath + 'Change', callback);  
  },                                                                
  unsubscribe: function(obj, keypath, callback) {                   
    var _ref;                                                       
    return (_ref = obj.afterHandle) != null ? _ref.detach() : void 0;  
  },                                                                
  read: function(obj, keypath) {                                    
    return obj.get(keypath);                                        
  },                                                                
  publish: function(obj, keypath, value) {                          
    return obj.set(keypath, value);                                 
  }                                                                 
```