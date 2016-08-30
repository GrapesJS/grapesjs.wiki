# AssetManager

-   [add](#add)
-   [get](#get)
-   [getAll](#getall)
-   [remove](#remove)
-   [store](#store)
-   [load](#load)

Before using this methods you should get first the module from the editor instance, in this way:

```js
var assetManager = editor.AssetManager;
```

**Parameters**

-   `config` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Configurations
    -   `config.assets` **[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>=** Default assets (optional, default `[]`)
    -   `config.uploadText` **[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** Upload text (optional, default `'Dropfileshereorclicktoupload'`)
    -   `config.upload` **[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** Where to send upload data. Expects as return a JSON with asset/s object
        as: {data: [{src:'...'}, {src:'...'}]} (optional, default `''`)

**Examples**

```javascript
...
{
  assets: [
  {src:'path/to/image.png'},
    ...
 ],
 upload: 'http://dropbox/path', // Set to false to disable it
 uploadText: 'Drop files here or click to upload',
}
```

Returns **this**


# add

Add new asset/s to the collection. URLs are supposed to be unique

**Parameters**

-   `asset` **([string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)\|[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)\|[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)>|[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>)** URL strings or an objects representing the resource.

**Examples**

```javascript
// In case of strings, would be interpreted as images
assetManager.add('http://img.jpg');
assetManager.add(['http://img.jpg', './path/to/img.png']);

// Using objects you could indicate the type and other meta informations
assetManager.add({
  src: 'http://img.jpg',
  //type: 'image',  //image is default
  height: 300,
width: 200,
});
assetManager.add([{
  src: 'http://img.jpg',
},{
  src: './path/to/img.png',
}]);
```

Returns **Model**

# get

Returns the asset by URL

**Parameters**

-   `src` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** URL of the asset

**Examples**

```javascript
var asset = assetManager.get('http://img.jpg');
```

Returns **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Object representing the asset

# getAll

Return all assets

Returns **Collection**

# load

Load data from the passed object, if the object is empty will try to fetch them
autonomously from the storage manager.
The fetched data will be added to the collection

**Parameters**

-   `data` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Object of data to load

**Examples**

```javascript
var assets = assetManager.load();
// The format below will be used by the editor model
// to load automatically all the stuff
var assets = assetManager.load({
  assets: [...]
});
```

Returns **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Loaded assets

# remove

Remove the asset by its URL

**Parameters**

-   `src` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** URL of the asset

**Examples**

```javascript
assetManager.remove('http://img.jpg');
```

Returns **this**

# store

Store assets data to the selected storage

**Parameters**

-   `noStore` **[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)** If true, won't store

**Examples**

```javascript
var assets = assetManager.store();
```

Returns **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Data to store
