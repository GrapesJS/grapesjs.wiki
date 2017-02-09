# Components

The Component is the base element for the template composition and usually elements like images,
text boxes, maps, etc. fit perfectly in this concept. The concept of the component was made to allow
the developer to bind different behaviors to different elements. Like an example, double clicking on
the image should open the Asset Manager.

## Built-in components
* Text
* Image
* Video
* Link
* Map
* Table
* Row (for the table)
* Cell (for the table)


## Component recognition

When we pass an HTML string to the editor like this:

```html
<div>
  <img src="https://path/image" />
  <span title="foo">bar</span>
</div>
```
How does the editor recognize which Component to bind to the `img` element and what to do with the `span` one?
Each Component inherits, from the base one, a particular static method

```js
/**
 * @param {HTMLElement} el
 * @return {Object}
 */
isComponent: function(el) {
  ...
}
```

-- LAST REVIEW END

This method gives us the possibility to recognize and bind component types to each HTMLElement (div, img, iframe, etc.). Each HTML element introduced inside the canvas will be processed by `isComponent` of all available types and if it's match, the object represented the type will be returned.   So, for example, for the image component this method looks like this:

```js
// Image component
isComponent: function(el) {
  if(el.tagName == 'IMG')
    return {type: 'image'};
}
```
Let's try with something that might be look a little bit tricky. What about a Google's Map?!? Google's maps are generally embedded as `iframe`s, but the template can be composed by a lot of different `iframe`s, how can I tell the editor that a particular iframe is actually a Google's map. Well, this part is up to you to understand the right pattern, you get the `HTMLElement` so you can make all checks you want and in this particular case this pattern is used:

```js
// Map component
isComponent: function(el) {
	if(el.tagName == 'IFRAME' && /maps\.google\.com/.test(el.src)) {
		return {type: 'map', src: el.src};
	}
},
```
So as you see, in addition to `tagName` check, we also used the `src` property, but you can actually override it with you own logic by extending the built-in component in this way:

```js
var componentManager = editor.DomComponents;
var originalMap = componentManager.getComponentType('map');

componentManager.addComponentType('map', {
  model: originalMap.model.extend({}, {
    isComponent: function(el) {
      // ... your logic
		},
  }),
  view: originalMap.view
});
```

Anyway, with this approach you're able to bind any kind of element, even more complex, like for example, *tabs component* where the structure depends also on the elements inside it. The DOM parser will continue to process also children elements and if you want to prevent this you have to return the object with an empty array of components, in this way:

```js
// TODO
// Some component
isComponent: function(el) {
	//... some logic here
		return {
      components: [],
      //... other stuff
    };
},
```


The component, generally speaking, is rendered (in canvas) in the same way as how it'll be later exported, but sometime you gonna need things
work differently...
