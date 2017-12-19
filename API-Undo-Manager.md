### Table of Contents

-   [UndoManager](#undomanager)
-   [getConfig](#getconfig)
-   [add](#add)
-   [remove](#remove)
-   [removeAll](#removeall)
-   [start](#start)
-   [stop](#stop)
-   [undo](#undo)
-   [undoAll](#undoall)
-   [redo](#redo)
-   [redoAll](#redoall)
-   [hasUndo](#hasundo)
-   [hasRedo](#hasredo)
-   [getStack](#getstack)
-   [clear](#clear)

## UndoManager

This module allows to manage the stack of changes applied in canvas

You can access the module in this way

```js
const um = editor.UndoManager;
```

## getConfig

Get module configurations

**Examples**

```javascript
const config = um.getConfig();
// { ... }
```

Returns **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Configuration object

## add

Add an entity (Model/Collection) to track
Note: New Components and CSSRules will be added automatically

**Parameters**

-   `entity` **(Model | Collection)** Entity to track

**Examples**

```javascript
um.add(someModelOrCollection);
```

Returns **this**

## remove

Remove and stop tracking the entity (Model/Collection)

**Parameters**

-   `entity` **(Model | Collection)** Entity to remove

**Examples**

```javascript
um.remove(someModelOrCollection);
```

Returns **this**

## removeAll

Remove all entities

**Examples**

```javascript
um.removeAll();
```

Returns **this**

## start

Start/resume tracking changes

**Examples**

```javascript
um.start();
```

Returns **this**

## stop

Stop tracking changes

**Examples**

```javascript
um.stop();
```

Returns **this**

## undo

Undo last change

**Examples**

```javascript
um.undo();
```

Returns **this**

## undoAll

Undo all changes

**Examples**

```javascript
um.undoAll();
```

Returns **this**

## redo

Redo last change

**Examples**

```javascript
um.redo();
```

Returns **this**

## redoAll

Redo all changes

**Examples**

```javascript
um.redoAll();
```

Returns **this**

## hasUndo

Checks if exists an available undo

**Examples**

```javascript
um.hasUndo();
```

Returns **[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)**

## hasRedo

Checks if exists an available redo

**Examples**

```javascript
um.hasRedo();
```

Returns **[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)**

## getStack

Get stack of changes

**Examples**

```javascript
const stack = um.getStack();
stack.each(item => ...);
```

Returns **Collection**

## clear

Clear the stack

**Examples**

```javascript
um.clear();
```

Returns **this**
