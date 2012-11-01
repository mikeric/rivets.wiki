A directory of custom binders. If you've implemented a binding routine that you've found useful, chances are others will to. This is a place to share them. For the core bindingers, check out the [Core Binders](https://github.com/mikeric/rivets/wiki/Core-Binders) page.

### addclass

Adds a new class to the element (using the attribute value) in addition to any existing ones. On subsequent changes, the previously added class is replaced with the new one.

```javascript
rivets.binders.addclass = function(el, value) {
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

```html
<!-- Set item.icon to "star" -->
<i class="icon star" data-addclass="item.icon"></i>

<!-- Set item.icon to "retweet" -->
<i class="icon retweet" data-addclass="item.icon"></i>
```

### src-strict

Similar to `src`, but only updates the element's src attribute if the image url successfully loads.

```javascript
rivets.binders['src-strict'] = function(el, value) {
  var img = new Image()

  img.onload = function() {
    $(el).attr('src', value)
  }

  img.src = value
}
```