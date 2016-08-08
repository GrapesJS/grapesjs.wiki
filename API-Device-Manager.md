# DeviceManager

-   [add](#add)
-   [get](#get)
-   [getAll](#getall)

Before using methods you should get first the module from the editor instance, in this way:

```js
var deviceManager = editor.DeviceManager;
```

**Parameters**

-   `config` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Configurations
    -   `config.devices` **[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>=** Default devices (optional, default `[]`)

**Examples**

```javascript
...
deviceManager: {
   devices: [
     {name: 'Desktop', width: ''}
     {name: 'Tablet', width: '991px'}
   ],
}
...
```

# add

Add new device to the collection. URLs are supposed to be unique

**Parameters**

-   `name` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Device name
-   `width` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Width of the device
-   `opts` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Custom options

**Examples**

```javascript
deviceManager.add('Tablet', '900px');
```

Returns **Device** Added device


# get

Return device by name

**Parameters**

-   `name` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Name of the device

**Examples**

```javascript
var device = deviceManager.get('Tablet');
console.log(JSON.stringify(device));
// {name: 'Tablet', width: '900px'}
```

# getAll

Return all devices

**Examples**

```javascript
var devices = deviceManager.getAll();
console.log(JSON.stringify(devices));
// [{name: 'Desktop', width: ''}, ...]
```

Returns **Collection**
