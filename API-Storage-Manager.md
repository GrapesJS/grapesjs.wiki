### Table of Contents

-   [isAutosave](#isautosave)
-   [setAutosave](#setautosave)
-   [getStepsBeforeSave](#getstepsbeforesave)
-   [setStepsBeforeSave](#setstepsbeforesave)
-   [add](#add)
-   [get](#get)
-   [getStorages](#getstorages)
-   [getCurrent](#getcurrent)
-   [setCurrent](#setcurrent)
-   [store](#store)
-   [load](#load)


Before using methods you should get first the module from the editor instance, in this way:

```js
var storageManager = editor.StorageManager;
```

## isAutosave

Checks if autosave is enabled

Returns **[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)**

## setAutosave

Set autosave value

**Parameters**

-   `v` **[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)**

Returns **this**

## getStepsBeforeSave

Returns number of steps required before trigger autosave

Returns **[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)**

## setStepsBeforeSave

Set steps required before trigger autosave

**Parameters**

-   `v` **[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)**

Returns **this**

## add

Add new storage

**Parameters**

-   `id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Storage ID
-   `storage` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Storage wrapper
    -   `storage.load` **[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function)** Load method
    -   `storage.store` **[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function)** Store method

**Examples**

```javascript
storageManager.add('local2', {
  load: function(keys, clb) {
    var res = {};
    for (var i = 0, len = keys.length; i < len; i++){
      var v = localStorage.getItem(keys[i]);
      if(v) res[keys[i]] = v;
    }
    clb(res); // might be called inside some async method
  },
  store: function(data, clb) {
    for(var key in data)
      localStorage.setItem(key, data[key]);
    clb(); // might be called inside some async method
  }
});
```

Returns **this**

## get

Returns storage by id

**Parameters**

-   `id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Storage ID

Returns **([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | null)**

## getStorages

Returns all storages

Returns **[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)**

## getCurrent

Returns current storage type

Returns **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

## setCurrent

Set current storage type

**Parameters**

-   `id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Storage ID

Returns **this**

## store

Store key-value resources in the current storage

**Parameters**

-   `data` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Data in key-value format, eg. {item1: value1, item2: value2}
-   `clb` **[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function)** Callback function

**Examples**

```javascript
storageManager.store({item1: value1, item2: value2});
```

Returns **([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | null)**

## load

Load resource from the current storage by keys

**Parameters**

-   `keys` **([string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) \| [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)&lt;[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)>)** Keys to load
-   `clb` **[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function)** Callback function

**Examples**

```javascript
storageManager.load(['item1', 'item2'], res => {
 // res -> {item1: value1, item2: value2}
});
storageManager.load('item1', res => {
// res -> {item1: value1}
});
```
