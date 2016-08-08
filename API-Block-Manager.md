# BlockManager

-   [add](#add)
-   [get](#get)
-   [getAll](#getall)
-   [render](#render)

Block manager helps managing various, draggable, piece of contents that could be easily reused inside templates.

Before using methods you should get first the module from the editor instance, in this way:

```js
var blockManager = editor.BlockManager;
```

**Parameters**

-   `config` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Configurations
    -   `config.blocks` **[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>=** Default blocks (optional, default `[]`)

**Examples**

```javascript
...
blockManager: {
   blocks: [
     {id:'h1-block' label: 'Heading', content:'<h1>...</h1>'},
     ...
   ],
}
...
```

# add

Add new block to the collection.

**Parameters**

-   `id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Block id
-   `opts` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Options
    -   `opts.label` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Name of the block
    -   `opts.content` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** HTML content
    -   `opts.attributes` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)=** Block attributes (optional, default `{}`)

**Examples**

```javascript
blockManager.add('h1-block', {
  label: 'Heading',
  content: '<h1>Put your title here</h1>',
  attributes: {
    title: 'Insert h1 block'
  }
});
```

Returns **Block** Added block

# get

Return block by id

**Parameters**

-   `id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Block id

**Examples**

```javascript
var block = blockManager.get('h1-block');
console.log(JSON.stringify(block));
// {label: 'Heading', content: '<h1>Put your ...', ...}
```

# getAll

Return all blocks

**Examples**

```javascript
var blocks = blockManager.getAll();
console.log(JSON.stringify(blocks));
// [{label: 'Heading', content: '<h1>Put your ...'}, ...]
```

Returns **Collection**

# render

Render blocks

Returns **[HTMLElement](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)**
