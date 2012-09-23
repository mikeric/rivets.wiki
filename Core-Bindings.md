A basic rundown on the core binding routines included with Rivets.js.

### text

Sets the element's text when an observed attribute changes.

```html
<h1 data-text="item.title"></h1>
```

### html

Sets the element's html context when an observed attribute changes.

```html
<span data-html="item.summary"></span>
```

### value

Sets the element's value when the attribute changes and sets the object's attribute value when the input element changes (bi-directional).

```html
<input type="text" data-value="item.title">
```

### show/hide

Shows or hides the element when the attribute changes (based on the incoming value's truthy/falsey evaluation).

```html
<section data-show="user.admin">
  <button>Remove</button>
</section>
```

### enabled/disabled


Enables or disables the element when the attribute changes (based on the incoming value's truthy/falsey evaluation).

```html
<button data-enabled="user.isReviewer">Highlight</button>
```


### checked/unchecked


Checks or unchecks the element when the attribute changes (based on the incoming value's truthy/falsey evaluation). Also sets the object's attribute value to true/false when the element changes (bi-directional).

Use this instead of *value* when binding to checkboxes or radio buttons.

```html
<input type="checkbox" data-checked="item.enabled">
```

### on-[event]

Binds a function to the **[event]** event on the element. Will also unbind/bind when the attribute changes if going through the adapter.

```html
<button data-on-click="item.destroy">remove</button>
```

```html
<div data-on-hover="item.showPreview">preview</div>
```

If the function that you're binding to is not accessible through your adapter (likely the case if you're using [Backbone.js](http://backbonejs.org/) or a similar model), make sure to use the adapter bypass syntax:

```html
<button data-on-click="item:destroy">remove</button>
```

Note that when using the bypass syntax, if you change the function after calling `rivets.bind`, the event handler won't get set to the new function. You need to call `binding.sync` at that point, which will unbind the old handler and bind a new one for the new function.

### each-[item]

Loops over items in an array and appends bound instances of that element in place. A new context is available on that element and it's children for the iterated **[item]**, which you can also bind to.

Note that all contexts available in the parent binding are still available in the iterated context as well.

```html
<ul>
  <li data-each-todo="list.todos">
    <input type="checkbox" data-checked="todo.done">
    <span data-text="todo.summary"></span>
  </li>
<ul>
```

### class-[classname]

Adds or removes the **[classname]** class on the element when the attribute changes (based on the incoming value's truthy/falsey evaluation).

```html
<li data-class-enabled="item.enabled" data-text="item.title"></li>
```

### [attribute]

If your binding declaration does not match any of the above routines, it will fallback to use this binding. This binding simply sets the value for the specified **[attribute]**.

```html
<input type="text" data-placeholder="field.placeholder">
```

```html
<li data-id="item.id" data-text="item.title"></li>
```