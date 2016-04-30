# StyleManager

-   [addSector](#addsector)
-   [getSector](#getsector)
-   [getSectors](#getsectors)
-   [addProperty](#addproperty)
-   [getProperty](#getproperty)
-   [getProperties](#getproperties)
-   [render](#render)

With Style Manager you basically build categories (called sectors) of CSS properties which could be used to custom components and classes.
You can init the editor with all sectors and properties via configuration

```js
var editor = new GrapesJS({
    ...
 styleManager: {...} // Check below for the possible properties
    ...
});
```

Before using methods you should get first the module from the editor instance, in this way:

```js
var styleManager = editor.get('StyleManager');
```

**Parameters**

-   `config` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Configurations
    -   `config.sectors` **[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>=** Array of possible sectors (optional, default `[]`)

**Examples**

```javascript
...
styleManager: {
    sectors: [{
        id: 'dim',
     name: 'Dimension',
     properties: [{
        name: 'Width',
        property: 'width',
        type: 'integer',
        units: ['px', '%'],
        defaults: 'auto',
        min: 0,
}],
    }],
}
...
```

# addProperty

Add property to the sector identified by id

**Parameters**

-   `sectorId` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Sector id
-   `property` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Property object
    -   `property.name` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** Name of the property (optional, default `''`)
    -   `property.property` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** CSS property, eg. `min-height` (optional, default `''`)
    -   `property.type` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** Type of the property: integer | radio | select | color | file | composite | stack (optional, default `''`)
    -   `property.units` **[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)>=** Unit of measure available, eg. ['px','%','em']. Only for integer type (optional, default `[]`)
    -   `property.unit` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** Default selected unit from `units`. Only for integer type (optional, default `''`)
    -   `property.min` **[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)=** Min possible value. Only for integer type (optional, default `null`)
    -   `property.max` **[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)=** Max possible value. Only for integer type (optional, default `null`)
    -   `property.defaults` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** Default value (optional, default `''`)
    -   `property.info` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** Some description (optional, default `''`)
    -   `property.icon` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** Class name. If exists no text will be displayed (optional, default `''`)
    -   `property.preview` **[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)=** Show layers preview. Only for stack type (optional, default `false`)
    -   `property.functionName` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** Indicates if value need to be wrapped in some function, for istance `transform: rotate(90deg)` (optional, default `''`)
    -   `property.properties` **[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>=** Nested properties for composite and stack type (optional, default `[]`)
    -   `property.layers` **[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>=** Layers for stack properties (optional, default `[]`)
    -   `property.list` **[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>=** List of possible options for radio and select types (optional, default `[]`)

**Examples**

```javascript
var property = styleManager.addProperty('mySector',{
  name: 'Minimum height',
  property: 'min-height',
  type: 'select',
  defaults: '100px',
  list: [{
    value: '100px',
    name: '100',
   },{
    value: '200px',
    name: '200',
   }],
});
```

Returns **(Property|null)** Added Property or `null` in case sector doesn't exist

# addSector

Add new sector to the collection. If the sector with the same id already exists,
that one will be returned

**Parameters**

-   `id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Sector id
-   `sector` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Object representing sector
    -   `sector.name` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)=** Sector's label (optional, default `''`)
    -   `sector.open` **[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)=** Indicates if the sector should be opened (optional, default `true`)
    -   `sector.properties` **[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).&lt;[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>=** Array of properties (optional, default `[]`)

**Examples**

```javascript
var sector = styleManager.addSector('mySector',{
  name: 'My sector',
  open: true,
  properties: [{ name: 'My property'}]
});
```

Returns **Sector** Added Sector

# getProperties

Get properties of the sector

**Parameters**

-   `sectorId` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Sector id

**Examples**

```javascript
var properties = styleManager.getProperties('mySector');
```

Returns **Properties** Collection of properties

# getProperty

Get property by its CSS name and sector id

**Parameters**

-   `sectorId` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Sector id
-   `name` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** CSS property name, eg. 'min-height'

**Examples**

```javascript
var property = styleManager.getProperty('mySector','min-height');
```

Returns **(Property|null)**

# getSector

Get sector by id

**Parameters**

-   `id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Sector id

**Examples**

```javascript
var sector = styleManager.getSector('mySector');
```

Returns **(Sector|null)**

# getSectors

Get all sectors

Returns **Sectors** Collection of sectors

# render

Render sectors and properties

Returns **[HTMLElement](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)**