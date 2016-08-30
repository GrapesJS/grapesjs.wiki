# StorageManager

-   [isAutosave](#isautosave)
-   [setAutosave](#setautosave)
-   [getStepsBeforeSave](#getstepsbeforesave)
-   [setStepsBeforeSave](#setstepsbeforesave)
-   [getStorages](#getstorages)
-   [getCurrent](#getcurrent)
-   [setCurrent](#setcurrent)
-   [add](#add)
-   [get](#get)
-   [store](#store)
-   [load](#load)

Before using methods you should get first the module from the editor instance, in this way:

```js
var storageManager = editor.StorageManager;
```

**Parameters**

-   `config` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Configurations
    -   `config.id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** The prefix for the fields, useful to differentiate storing/loading
        with multiple editors on the same page. For example, in local storage, the item of HTML will be saved like 'gjs-html' (optional, default `'gjs-'`)
    -   `config.autosave` **[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)=** Indicates if autosave mode is enabled, works in conjunction with stepsBeforeSave (optional, default `true`)
    -   `config.stepsBeforeSave` **[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)=** If autosave enabled, indicates how many steps/changes are necessary
        before autosave is triggered (optional, default `1`)
    -   `config.type` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** Default storage type. Available: 'local' | 'remote' | ''(do not store) (optional, default `'local'`)

**Examples**

```javascript
...
storageManager: {
  autosave: false,
  type: 'remote',
}
...
```


# add

Add new storage

**Parameters**

-   `id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Storage ID
-   `storage` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Storage wrapper
    -   `storage.load` **[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function)** Load method
    -   `storage.store` **[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function)** Store method

**Examples**

```javascript
storageManager.add('local2', {
  load: function(keys){
    var res = {};
    for (var i = 0, len = keys.length; i < len; i++){
      var v = localStorage.getItem(keys[i]);
      if(v) res[keys[i]] = v;
    }
    return res;
  },
  store: function(data){
    for(var key in data)
      localStorage.setItem(key, data[key]);
  }
});
```

Returns **this**

# get

Returns storage by id

**Parameters**

-   `id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Storage ID

Returns **([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)|null)**

# getCurrent

Returns current storage type

Returns **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

# getStepsBeforeSave

Returns number of steps required before trigger autosave

Returns **[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)**

# getStorages

Returns all storages

Returns **[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)**

# isAutosave

Checks if autosave is enabled

Returns **[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)**

# load

Load resource from the current storage by keys

**Parameters**

-   `keys` **([string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)\|[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)>)** Keys to load

**Examples**

```javascript
var data = storageManager.load(['item1', 'item2']);
// data -> {item1: value1, item2: value2}
var data2 = storageManager.load('item1');
// data2 -> {item1: value1}
```

Returns **([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)|null)** Loaded resources

# RemoteStorage

# setAutosave

Set autosave value

**Parameters**

-   `v` **[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)**

Returns **this**

# setCurrent

Set current storage type

**Parameters**

-   `id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Storage ID

Returns **this**

# setStepsBeforeSave

Set steps required before trigger autosave

**Parameters**

-   `v` **[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)**

Returns **this**

# store

Store key-value resources in the current storage

**Parameters**

-   `data` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Data in key-value format, eg. {item1: value1, item2: value2}

**Examples**

```javascript
storageManager.store({item1: value1, item2: value2});
```

Returns **([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)|null)**
