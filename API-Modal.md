# Modal

-   [open](#open)
-   [close](#close)
-   [isOpen](#isopen)
-   [setTitle](#settitle)
-   [getTitle](#gettitle)
-   [setContent](#setcontent)
-   [getContent](#getcontent)

Before using the methods you should get first the module from the editor instance, in this way:

```js
var modal = editor.Modal;
```

# close

Close the modal window

Returns **this**

# getContent

Get the content of the modal window

Returns **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

# getTitle

Returns the title of the modal window

Returns **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

# isOpen

Checks if the modal window is open

Returns **[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)**

# open

Open the modal window

Returns **this**

# setContent

Set the content of the modal window

**Parameters**

-   `content` **([string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)\|[HTMLElement](https://developer.mozilla.org/en-US/docs/Web/HTML/Element))** Content

**Examples**

```javascript
modal.setContent('<div>Some HTML content</div>');
```

Returns **this**

# setTitle

Set the title to the modal window

**Parameters**

-   `title` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Title

**Examples**

```javascript
modal.setTitle('New title');
```

Returns **this**
