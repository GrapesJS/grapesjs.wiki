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

> Check [Panels API Reference]


Now let's put some button inside

```js
...
  panels: {
    defaults  : [
      {
        id      : 'main-toolbar',
        buttons : [
          {
            id          : 'smile-btn',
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

> Check [Panels API Reference] for more details about Buttons


Assign commands is pretty easy, but before you should define one or use one of defaults ([Built-in commands](./Built-in-commands)). So in this case we gonna create a new one.

```js
...
  panels: {
    defaults  : [
      {
        id      : 'main-toolbar',
        buttons : [
          {
            id          : 'smile',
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


> Check [Commands API Reference]


Check the [demo](http://grapesjs.com/demo.html) for more complete usage of panels, buttons and built-in commands.


## Components

Components are elements inside the canvas, which can be drawn by commands or injected directly by configuration. In simple terms components represent the structure of our HTML document. Let's see how to add them via configuration

```js
...
  // Deactivate default local storage in case you've already used GrapesJS
  storageType: 'none',

  components: {
    defaults: [
      {
        style: { 'width':'300px', 'min-height':'100px', 'margin':'0 auto'},
      },
      {
        style: { 'width':'400px', 'min-height':'100px', 'margin':'0 auto'},
      },
      {
        style: { 'width':'500px', 'min-height':'100px', 'margin':'0 auto'},
      },
    ],
  }
...
```
We added 3 simple components with some basic style. If you refresh probably you'll see the same empty page but are actually there (check with the inspector), you only need to highlight them.
For this purpose already exists a command, so add it to your panel in this way

```js
...
  panels: {
    defaults  : [
      {
        id      : 'main-toolbar',
        buttons : [
          {
            id: 'smile',
            ...
          },
          {
            id        : 'vis',
            className : 'fa fa-eye',
            command   : 'sw-visibility',
            context   : 'some-random-context', // For grouping context of buttons in the same panel
            active    : true,
          },
        ],
      }
    ],
  },
...
```
Worth to note the use of `context` option (try to click 'smile' command without it) and `active` to enable it on render.
Now you should be able to see blocks inside canvas.

[[img/blocks3.jpg]]

You could add other commands to enable interaction with blocks. Check [Built-in commands](./Built-in-commands) to get more information

> Check [Components API Reference]

## Style Manager

Any HTML structure requires, at some point, a proper style, so to meet this need the Style Manager was added as a built-in feature in GrapesJS. Style manager is composed by sectors, which group inside different types of CSS properties. So you can add, for instance, a `Dimension` sector for `width` and `height`, and an other one as `Typography` for `font-size` and `color`. So it's up to you decide how organize sectors.
Before diving into configurations of Style Manager you should know that it's not added by default so let's see how to enable it

To enable this module we rely on a built-in command `open-sm`, which shows up the Style Manager, that will add it in an other panel as a button

```js
...
panels: {
    defaults  : [
      {
        id      : 'main-toolbar',
        ...
      },{
        // If you use this id the default CSS should place this panel in top right corner for you
        id      : 'views',
        buttons : [
          {
            id        : 'open-style-manager',
            className : 'fa fa-paint-brush',
            command   : 'open-sm',
            active    : true,
          },
        ]
      }
    ],
},
...
```

After this you should able to see something like in the image below

[[img/enabled-sm.jpg]]

As you can see Style Manager is enabled but before using it you have to select an element in the canvas, for this purpose we can add an other button with a built-in command `select-comp` in this way

```js
...
  panels: {
    defaults  : [
      {
        id      : 'main-toolbar',
        buttons : [
          {
            id: 'smile',
            ...
          },
          {
            id         : 'select',
            className : 'fa fa-mouse-pointer',
            command   : 'select-comp',
          }
        ],
      }
    ],
  },
...
```
Done with this we can now focus on Style Manager configuration. Let's put few sectors with some property


```js
...
  styleManager : {
    sectors: [
      {
        name: 'Dimension',
        properties:[
          {
              // Just the name
              name      : 'Width',
              // CSS property
              property  : 'width',
              // Type of the input, options: integer | radio | select | color | file | composite | stack
              type      : 'integer',
              // Units, available only for 'integer' types
              units     : ['px', '%'],
              // Default value
              defaults  : 'auto',
              // Min value, available only for 'integer' types
              min       : 0,
          },{
              // Here I'm going to be more original
              name      : 'Minimum height',
              property  : 'min-height',
              type      : 'select',
              defaults  : '100px',
              // List of options, available only for 'select' and 'radio'  types
              list    : [{
                        value   : '100px',
                        name    : '100',
                      },{
                        value   : '200px',
                        name    : '200',
                      },{
                        value   : '300px',
                        name    : '300',
                      }],
          }
        ]
      },{
        name: 'Extra',
        // Sectors are expanded by default so put this one closed
        open: false,
        properties:[
          {
            name      : 'Background',
            property  : 'background-color',
            type      : 'color',
            defaults:   'none'
          },{
            name    : 'Box shadow',
            property  : 'box-shadow',
            type    : 'stack',
            preview   : true,
            // List of nested properties, available only for 'stack' and 'composite'  types
            properties  : [{
                    name:     'Shadow type',
                    // Nested properties with stack/composite type don't require proper 'property' name
                    // as all of them will be merged to parent property, eg. box-shadow: X Y ...;
                    property:   'shadow-type',
                    type:     'select',
                    defaults:   '',
                    list:   [ { value : '', name : 'Outside', },
                                { value : 'inset', name : 'Inside', }],
                  },{
                    name:     'X position',
                    property:   'shadow-x',
                    type:     'integer',
                    units:    ['px','%'],
                    defaults :  0,
                  },{
                    name:     'Y position',
                    property:   'shadow-y',
                    type:     'integer',
                    units:    ['px','%'],
                    defaults :  0,
                  },{
                    name:     'Blur',
                    property: 'shadow-blur',
                    type:     'integer',
                    units:    ['px'],
                    defaults :  0,
                    min:    0,
                  },{
                    name:     'Spread',
                    property:   'shadow-spread',
                    type:     'integer',
                    units:    ['px'],
                    defaults :  0,
                  },{
                    name:     'Color',
                    property:   'shadow-color',
                    type:     'color',
                    defaults:   'black',
                  },],
          }
        ]
      }
    ]
  },
...
```

Now you should be able to style your components

[[img/style-comp.jpg]]


> Check [Style Manager API Reference]


[Panels API Reference]: <API-Panels>
[Commands API Reference]: <API-Commands>
[Components API Reference]: <API-Components>
[Style Manager API Reference]: <API-Style-Manager>