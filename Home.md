# Getting started

This page will introduce you to the main options of GrapesJS and how it works, in the way to be able to create your custom editor.

Pretty minimalistic way to create an instance of GrapesJS could be this:

```html
<script src="http://code.jquery.com/jquery-2.2.0.min.js"></script>
<link rel="stylesheet" href="path/to/grapes.min.css">
<script src="path/to/grapes.min.js"></script>

<div id="gjs"></div>

<script type="text/javascript">
  var gjs  = new GrapesJS({
      container : '#gjs',
  });
  gjs.render();
</script>
```

As you see, is enough an empty `<div>` and an instance of GrapesJS with some basic configuration. Unfortunately you'll be pretty much disappointed with the result, that might appear in something like this:

[[img/empty-gjs.png]]

It's empty and there is nothing to interact with. Before you start to create things you should know that GrapesJS is composed basically by a canvas (where you will 'draw') and panels (which will contain buttons or other stuff)

[[img/canvas-panels.jpg]]

The render of above configuration already contains an empty canvas and one panel (created by default, later it will be clear why of this empty panel).
Let's see how to extend our editor with some basic toolbar panel

```js
...
  var gjs  = new GrapesJS({

      container : '#gjs',

      panels    : {
        defaults: [
          {
            id: 'main-toolbar',
          }
        ],
      }
  });
...
```
In this example we set a panel with 'main-toolbar' as an id and after the render we'll see nothing more than an empty div added to our panels. With some CSS we could put it more in evidence and we might see something like shown in the image below, with the new panel on the left:

[[img/new-panel.png]]

> Panels API Reference cooming soon


Now let's put some button inside

```js
...
  panels: {
    defaults  : [
      {
        id      : 'main-toolbar',
        buttons : [
          {
            id          : 'select',
            className   : 'fa fa-smile-o',
            attributes  : { title: 'Smile' }
          }
        ],
      }
    ],
  }
...
```

If we refresh the page we might see some changes ('fa fa-smile-o' are from FontAwesome set, so be sure to have placed correctly the font directory)

[[img/new-btn.png]]

Yeah, the button is pretty nice and happy, but useless without any command assigned, if you click on it nothing gonna happen.

> Buttons API Reference cooming soon


Assign commands is pretty easy, but before you should define one or use one of defaults ([Built-in commands](./Built-in\ commands.md)). So in this case we gonna create a new one.

```js
...
  panels: {
    defaults  : [
      {
        id      : 'main-toolbar',
        buttons : [
          {
            id          : 'select',
            className   : 'fa fa-smile-o',
            attributes  : { title: 'Smile' },
            command     : 'helloWorld',
          }
        ],
      }
    ],
  },
  commands: {
    defaults: [
      {
        id: 'helloWorld',

        run:  function(serviceManager, senderBtn){
          // Deactivate button immediately after the call
          senderBtn.set('active', false);
          alert('Hello world!');
        },

        stop:  function(serviceManager, senderBtn){
        },
      }
    ]
  }
...
```
As you see we added a new command `helloWorld` and used its `id` as an identifier inside `button.command`. In addition to this we've also implemented two required methods, `run` and `stop`, to make button do something.

[[img/btn-clicked.png]]


> Commands API Reference cooming soon


Check the [demo](http://grapesjs.com/demo.html) for more complete usage of panels, buttons and built-in commands.

