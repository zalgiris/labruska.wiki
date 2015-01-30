### JSON attributes 

Along with regular fields like `name` and `price` Product table has a json field `attrs` which is a free-form store of any data. So, you can create a product with attibutes like `width`, `height` or `color` without any additional definitions.

#### Attributes are searchable

All product attributes are searchable by default. Once you create a product with attribute `color` you can filter products by it. See methods below.

![Product](https://dl.dropboxusercontent.com/u/4763833/labruska/wiki/products.png)

### Where is product category and brand?

Store everything in `attrs`. Just save your product 2 more attributes: `category` and `brand`. They will be searchable as other attrs.

**Where to store categories tree and brands list**? Use multi-purpose [Lookup&nbsp;API](https://github.com/onikonychev/labruska/wiki/Lookups-API).


### Get methods

```coffee
api = require 'labruska'
stores = api.stores

stores.getIdByDomain "mystore.com", (err, store_id)->
  console.log "store_id: #{store_id}"

stores.getByDomain "mystore.com", (err, store)->
  console.log "store object: #{JSON.stringify(store)}"

stores.getById 1, (err, store)->
  console.log "store object: #{JSON.stringify(store)}"
```

### Update methods
Universal method is used. Fields you are passing are updated, other fields remain unchanged.

```coffee
opts =
  store_id: 1
  name: "New store name"
  settings: 
      address: "New store address"
      payment: "Mastercard"
  
stores.update opts, (err, store)->
  console.log "Updated store object: #{JSON.stringify(store)}"
```

### Removing store
```coffee
stores.deactivate store_id, (err, store)->
stores.activate store_id, (err, store)->
```