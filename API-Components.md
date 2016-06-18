# Components

-   [getWrapper](#getwrapper)
-   [getComponents](#getcomponents)
-   [addComponent](#addcomponent)
-   [clear](#clear)
-   [render](#render)

With this module is possible to manage all the HTML structure inside the canvas
You can init the editor with initial components via configuration

```js
var editor = grapesjs.init({
  ...
 domComponents: {...} // Check below for the possible properties
  ...
});
```

Before using methods you should get first the module from the editor instance, in this way:

```js
var ComponentsService = editor.DomComponents;
```

**Parameters**

-   `config` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Configurations
    -   `config.defaults` **([string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)\|[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>)=** HTML string or an array of possible components (optional, default `[]`)

**Examples**

```javascript
...
domComponents: {
  defaults: '<div>Hello world!</div>',
}
...
```

# addComponent

Add new components to the wrapper's children. It's the same
as 'ComponentsService.getComponents().add(...)'

**Parameters**

-   `component` **([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)|Component|[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>)** Component/s to add
    -   `component.tagName` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** Tag name (optional, default `'div'`)
    -   `component.type` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** Type of the component. Available: ''(default), 'text', 'image' (optional, default `''`)
    -   `component.removable` **[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)=** If component is removable (optional, default `true`)
    -   `component.movable` **[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)=** If is possible to move the component around the structure (optional, default `true`)
    -   `component.droppable` **[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)=** If is possible to drop inside other components (optional, default `true`)
    -   `component.badgable` **[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)=** If the badge is visible when the component is selected (optional, default `true`)
    -   `component.stylable` **[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)=** If is possible to style component (optional, default `true`)
    -   `component.copyable` **[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)=** If is possible to copy&paste the component (optional, default `true`)
    -   `component.content` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** String inside component (optional, default `''`)
    -   `component.style` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)=** Style object (optional, default `{}`)
    -   `component.attributes` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)=** Attribute object (optional, default `{}`)

**Examples**

```javascript
// Example of a new component with some extra property
var comp1 = ComponentsService.addComponent({
  tagName: 'div',
  removable: true, // Can't remove it
  movable: true, // Can't move it
  copyable: true, // Disable copy/past
  content: 'Content text', // Text inside component
  style: { color: 'red'},
  attributes: { title: 'here' }
});
```

Returns **(Component|[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;Component>)** Component/s added

# clear

Remove all components

Returns **this**


# getComponents

Returns wrapper's children collection. Once you have the collection you can
add other Components(Models) inside. Each component can have several nested
components inside and you can nest them as more as you wish.

**Examples**

```javascript
// Let's add some component
var wrapperChildren = ComponentsService.getComponents();
var comp1 = wrapperChildren.add({
  style: { 'background-color': 'red'}
});
var comp2 = wrapperChildren.add({
  tagName: 'span',
  attributes: { title: 'Hello!'}
});
// Now let's add an other one inside first component
// First we have to get the collection inside. Each
// component has 'components' property
var comp1Children = comp1.get('components');
// Procede as before. You could also add multiple objects
comp1Children.add([
  { style: { 'background-color': 'blue'}},
  { style: { height: '100px', width: '100px'}}
]);
// Remove comp2
wrapperChildren.remove(comp2);
```

Returns **Components** Collection of components

# getWrapper

Returns root component inside the canvas. Something like <body> inside HTML page
The wrapper doesn't differ from the original Component Model

**Examples**

```javascript
// Change background of the wrapper and set some attribute
var wrapper = ComponentsService.getWrapper();
wrapper.set('style', {'background-color': 'red'});
wrapper.set('attributes', {'title': 'Hello!'});
```

Returns **Component** Root Component

# render

Render and returns wrapper element with all components inside.
Once the wrapper is rendered, and it's what happens when you init the editor,
the all new components will be added automatically and property changes are all
updated immediately

Returns **[HTMLElement](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)**
