# Commands

-   [add](#add)
-   [get](#get)

You can init the editor with all necessary commands via configuration

```js
var editor = grapesjs.init({
  ...
 commands: {...} // Check below for the properties
  ...
});
```

Before using methods you should get first the module from the editor instance, in this way:

```js
var commands = editor.Commands;
```

**Parameters**

-   `config` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Configurations
    -   `config.defaults` **[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>=** Array of possible commands (optional, default `[]`)

**Examples**

```javascript
...
commands: {
  defaults: [{
    id: 'helloWorld',
    run:  function(editor, sender){
      alert('Hello world!');
    },
    stop:  function(editor, sender){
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
commands.add('myCommand', {
  run:  function(editor, sender){
    alert('Hello world!');
  },
  stop:  function(editor, sender){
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
var myCommand = commands.get('myCommand');
myCommand.run();
```

Returns **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Object representing the command
