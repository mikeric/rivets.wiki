A directory of custom bindings. If you've implemented a binding routine that you've found useful, chances are others will to. This is a place to share them. For the core binding routines, check out the [Core Bindings](https://github.com/mikeric/rivets/wiki/Core-Bindings) page.

### addclass

Adds a new class to the element (using the attribute value) in addition to any existing ones. On subsequent changes, the previously added class is replaced with the new one.

```javascript
rivets.routines.addclass = function(el, value) {
  if(el.addedClass) {
    $(el).removeClass(el.addedClass)
    delete el.addedClass
  }

  if(value) {
    $(el).addClass(value)
    el.addedClass = value
  }
}
```

```html
<i class="icon" data-addclass="item.icon"></i>
```

Set `item.icon` to `star`:

```html
<i class="icon star" data-addclass="item.icon"></i>
```

Set `item.icon` to `retweet`:

```html
<i class="icon retweet" data-addclass="item.icon"></i>
```