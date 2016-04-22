# Panels

* [addButton](#addbutton)
* [addPanel](#addpanel)
* [getButton](#getbutton)
* [getPanel](#getpanel)
* [getPanels](#getpanels)
* [render](#render)


This module manages panels and buttons inside the editor.
You can init the editor with all panels and buttons necessary via configuration

```js
var editor = new GrapesJS({
    ...
 panels: {...} // Check below for the possible properties
    ...
});
```

Before using methods you should get first the module from the editor instance, in this way:

```js
var panelService = editor.get('Panels');
```

**Parameters**

-   `config` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Configurations
    -   `config.defaults` **[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>=** Array of possible panels (optional, default `[]`)

**Examples**

```javascript
...
panels: {
    defaults: [{
     id: 'main-toolbar',
     buttons: [{
       id: 'btn-id',
       className: 'some',
       attributes: {
        title: 'MyTitle'
       }
     }],
    }],
}
...
```

# addButton

Add button to the panel

**Parameters**

-   `panelId` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Panel's ID
-   `button` **([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)|Button)** Button object or instance of Button

**Examples**

```javascript
var newButton = panelService.addButton('myNewPanel',{
    id: 'myNewButton',
    className: 'someClass',
    command: 'someCommand',
    attributes: { title: 'Some title'},
    active: false,
});
```

Returns **(Button|null)** Added button. Useful in case of passed button was an Object

# addPanel

Add new panel to the collection

**Parameters**

-   `panel` **([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)|Panel)** Object with right properties or an instance of Panel

**Examples**

```javascript
var newPanel = panelService.addPanel({
 id: 'myNewPanel',
    visible : true,
    buttons : [...],
});
```

Returns **Panel** Added panel. Useful in case of passed argument was an Object

# getButton

Get button from the panel

**Parameters**

-   `panelId` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Panel's ID
-   `id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Button's ID

**Examples**

```javascript
var button = panelService.getButton('myPanel','myButton');
```

Returns **(Button|null)**

# getPanel

Get panel by ID

**Parameters**

-   `id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Id string

**Examples**

```javascript
var myPanel = panelService.getPanel('myNewPanel');
```

Returns **(Panel|null)**

# getPanels

Returns the collection of panels

Returns **Collection** Collection of panel


# render

Render panels and buttons

Returns **[HTMLElement](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)**
