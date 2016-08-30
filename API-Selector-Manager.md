# SelectorManager

-   [add](#add)
-   [get](#get)
-   [getAll](#getall)

Selectors in GrapesJS are used in CSS Composer inside Rules and in Components as classes. To get better this concept let's take
a look at this code:

```css
span > #send-btn.btn{
 ...
}
```

```html
<span>
  <button id="send-btn" class="btn"></button>
</span>
```

In this scenario we get:
span     -> selector of type `tag`
send-btn -> selector of type `id`
btn      -> selector of type `class`

So, for example, being `btn` the same class entity it'll be easier to refactor and track things.

Before using methods you should get first the module from the editor instance, in this way:

```js
var selectorManager = editor.SelectorManager;
```

**Parameters**

-   `config` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Configurations
    -   `config.selectors` **[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>=** Default selectors (optional, default `[]`)
    -   `config.states` **[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>=** Default states (optional, default `[]`)
    -   `config.label` **[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** Classes label (optional, default `'Classes'`)
    -   `config.statesLabel` **[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** The empty state label (optional, default `'-State-'`)

**Examples**

```javascript
...
{
 selectors: [
   {name:'myselector1'},
    ...
 ],
 states: [{
   name: 'hover', label: 'Hover'
 },{
   name: 'active', label: 'Click'
 }],
 statesLabel: '- Selecte State -',
}
```

Returns **this**


# add

Add the new selector to collection if it's not already exists. Class type is a default one

**Parameters**

-   `name` **[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Selector name
-   `opts` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Selector options
    -   `opts.label` **[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** Label for the selector, if it's not provided the label will be the same as the name (optional, default `''`)
    -   `opts.type` **[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** Type of the selector. At the moment, only 'class' is available (optional, default `'class'`)

**Examples**

```javascript
var selector = selectorManager.add('selectorName');
// Same as
var selector = selectorManager.add('selectorName', {
  type: 'class',
  label: 'selectorName'
});
```

Returns **Model**

# get

Get the selector by its name

**Parameters**

-   `name` **[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Selector name

**Examples**

```javascript
var selector = selectorManager.get('selectorName');
```

Returns **(Model|null)**

# getAll

Get all selectors

Returns **Collection**
