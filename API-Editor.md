# Editor

-   [getConfig](#getconfig)
-   [getHtml](#gethtml)
-   [getCss](#getcss)
-   [getComponents](#getcomponents)
-   [setComponents](#setcomponents)
-   [getStyle](#getstyle)
-   [setStyle](#setstyle)
-   [getSelected](#getselected)
-   [runCommand](#runcommand)
-   [stopCommand](#stopcommand)
-   [store](#store)
-   [load](#load)
-   [render](#render)

Editor class contains the top level API which you'll probably use to custom the editor or extend it with plugins.
You get the Editor instance on init method

```js
var editor = grapesjs.init({...});
```

**Parameters**

-   `config` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Configurations
    -   `config.container` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** ='' Selector for the editor container, eg. '#myEditor'
    -   `config.components` **([string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)\|[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>)=** HTML string or object of components (optional, default `''`)
    -   `config.style` **([string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)\|[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>)=** CSS string or object of rules (optional, default `''`)
    -   `config.fromElement` **[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)=** If true, will fetch HTML and CSS from selected container (optional, default `false`)
    -   `config.copyPaste` **[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)=** Enable/Disable the possibility to copy(ctrl + c) & paste(ctrl + v) components (optional, default `true`)
    -   `config.undoManager` **[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)=** Enable/Disable undo manager (optional, default `true`)
    -   `config.autorender` **[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)=** If true renders editor on init (optional, default `true`)
    -   `config.height` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** Height for the editor container (optional, default `'900px'`)
    -   `config.width` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** Width for the editor container (optional, default `'100%'`)
    -   `config.storage` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)=** Storage manager configuration, see the relative documentation (optional, default `{}`)
    -   `config.styleManager` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)=** Style manager configuration, see the relative documentation (optional, default `{}`)
    -   `config.commands` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)=** Commands configuration, see the relative documentation (optional, default `{}`)
    -   `config.domComponents` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)=** Components configuration, see the relative documentation (optional, default `{}`)
    -   `config.panels` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)=** Panels configuration, see the relative documentation (optional, default `{}`)

**Examples**

```javascript
var editor = grapesjs.init({
  container : '#gjs',
  components: '<div class="txt-red">Hello world!</div>',
  style: '.txt-red{color: red}',
});
```

# getComponents

Returns components in JSON format object

Returns **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)**

# getConfig

Returns configuration object

Returns **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)**

# getCss

Returns CSS built inside canvas

Returns **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** CSS string

# getHtml

Returns HTML built inside canvas

Returns **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** HTML string

# getSelected

Returns selected component, if there is one

Returns **grapesjs.Component**

# getStyle

Returns style in JSON format object

Returns **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)**

# load

Load data from the current storage

Returns **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Stored data


# render

Render editor

Returns **[HTMLElement](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)**

# runCommand

Execute command

**Parameters**

-   `id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Command ID
-   `options` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Custom options

**Examples**

```javascript
editor.runCommand('myCommand', {someValue: 1});
```

# setComponents

Set components inside editor's canvas. This method overrides actual components

**Parameters**

-   `components` **([Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>|[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)\|[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))** HTML string or components model

**Examples**

```javascript
editor.setComponents('<div class="cls">New component</div>');
// or
editor.setComponents({
 type: 'text',
  classes:['cls'],
  content: 'New component'
});
```

Returns **this**

# setStyle

Set style inside editor's canvas. This method overrides actual style

**Parameters**

-   `style` **([Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>|[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)\|[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))** CSS string or style model

**Examples**

```javascript
editor.setStyle('.cls{color: red}');
//or
editor.setStyle({
  selectors: ['cls']
  style: { color: 'red' }
});
```

Returns **this**

# stopCommand

Stop the command if stop method was provided

**Parameters**

-   `id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Command ID
-   `options` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Custom options

**Examples**

```javascript
editor.stopCommand('myCommand', {someValue: 1});
```

# store

Store data to the current storage

Returns **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Stored data

