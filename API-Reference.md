## Contents

Under construction

### Asset Manager

This module manages all your uploaded assets (only images are available at the moment) and used where you need them.
You can init a lot of things already with the main configuration using this properties

```js
...
assetManager: {

    // Default collection of assets, eg. [ { src: 'path/to/img', height: 100, width: 50 } ]
    assets: [],

    // Indicates which storage to use. Available: local | remote | none
    storageType: 'local',

    // If 'remote' storage used, indicates where to store assets
    urlStore: 'http://localhost/assets/store',

    // If 'remote' storage used, indicates where to fetch assets
    // Expects an array of objects, eg. [ { src: 'path/to/img1'}, { src: 'path/to/img2'} ]
    urlLoad: 'http://localhost/assets/load',

    // Custom parameters to pass with store request
    paramsStore: {},

    // Callback before request
    beforeSend: function(jqXHR, settings){},

    // Callback after request
    onComplete: function(jqXHR,status){},

    // Where uploaded files will be send
    // Expects as return an object inside 'data' property, eg. { data: { src: 'uploaded/img'} }
    urlUpload: 'http://localhost/assets/upload',

    // Text on upload input
    uploadText: 'Drop files here or click to upload',

    // Disable upload input
    disableUpload: false,

    // Store assets data where the new one is added or deleted
    storeOnChange: true,

    // It could be useful to avoid send other requests, for saving assets,
    // after each upload if the uploader script has already done it
    storeAfterUpload: false,

  }
...
```

Methods
---------
optional?::function(Array<Data.Feature>)

Before using methods you should first get the module from the GrapesJs instance, in this way

```js
var am = gjs.get('AssetManager');

```

| Name | Return | Description |
|-------|--------|--------|
| addAsset(config:Object) | AssetManager.Asset| Creates new asset and adds it to the collection|
| getAssets() | AssetManager.Assets| Returns the iterable collection of assets|


addAsset

```js
am.addAsset({
  src: '',
});

```


### Panel Manager

addPanel()

getPanel()

addButton()

getButton()

