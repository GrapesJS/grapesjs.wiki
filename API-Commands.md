# Commands

-   [add](#add)
-   [get](#get)

This module manages commands which could be called mainly by buttons.
You can init the editor with all necessary commands via configuration

```js
var editor = new GrapesJS({
  ...
 commands: {...} // Check below for the properties
  ...
});
```

Before using methods you should get first the module from the editor instance, in this way:

```js
var commandsService = editor.get('Commands');
```

**Parameters**

-   `config` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Configurations
    -   `config.defaults` **[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>=** Array of possible commands (optional, default `[]`)
    -   `config.firstCentered` **[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)=** If true will center new first-level components (optional, default `true`)
    -   `config.minComponentH` **[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)=** Minimum height (in px) for new inserted components (optional, default `50`)
    -   `config.minComponentW` **[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)=** Minimum width (in px) for new inserted components (optional, default `50`)

**Examples**

```javascript
...
commands: {
 firstCentered: true,
 minComponentH: 100,
 minComponentW: 100,
  defaults: [{
    id: 'helloWorld',
    run:  function(serviceManager, senderBtn){
      alert('Hello world!');
    },
    stop:  function(serviceManager, senderBtn){
      alert('Stop!');
    },
  }],
},
...
```


# add

Add new command to the collection

**Parameters**

-   `id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Command's ID
-   `command` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Object representing you command. Methods `run` and `stop` are required

**Examples**

```javascript
commandsService.add('myCommand', {
  run:  function(serviceManager, senderBtn){
    alert('Hello world!');
  },
  stop:  function(serviceManager, senderBtn){
  },
});
```

Returns **this**

# get

Get command by ID

**Parameters**

-   `id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Command's ID

**Examples**

```javascript
var myCommand = commandsService.get('myCommand');
myCommand.run();
```

Returns **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Object representing the command
