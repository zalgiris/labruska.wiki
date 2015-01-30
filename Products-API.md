### JSON attributes 

Along with regular fields like `name` and `price` Product table has a json field `attrs` which is a free-form store of any data. So, you can create a product with attibutes like `width`, `height` or `color` without any additional definitions.

#### Attributes are searchable by default

All product attributes are searchable. Once you create a product with attribute `color` you can filter products by it. See methods below.

![Product](https://dl.dropboxusercontent.com/u/4763833/labruska/wiki/products.png)

### What about product category and brand?

Store everything in `attrs`. Just save your product 2 more attributes: `category` and `brand`. Use this way for marking products as featured, new arrivals etc. Remember: all attributes are searchable by default.

**Where to store categories tree and brands list**? Use multi-purpose [Lookup&nbsp;API](https://github.com/onikonychev/labruska/wiki/Lookups-API).


### Product list with filtering

```coffee
api = require 'labruska'
products = api.products

STORE_ID = 1 # See Stores API

query = 
  store_id: STORE_ID
  attrs:
     category: "Tablets"
     brand: ["Apple", "Samsung"]
     "3g" : true
     color: ["White", "Silver"]
  price: {min: 300, max: 500}
  page: 1
  perpage: 20
  sortby: "brand asc, price desc"


# Universal products list method
products.list query, (err, prodList)->
  console.log JSON.stringify(prodList)
```
Output:
```json
{
   "total": 192,
   "products": [
      {
         "id": 10,
         "store_id": 1,
         "sku": "apl-ipd3-16",
         "name": "Apple iPad Air 2 16GB 3G",
         "attrs": {
            "category": "Tablets",
            "brand": "Apple",
            "3g" : true,
            "color": "Silver",
            "resolution": "2048x1536",
            "os": "iOS 8"
         },
         "images": [{"src": "/e5/ipad.jpg", "w": 800, "h": 600}]
            
      }
      ...
   ]
}
```

### Save or update
Universal method `save` is used. If you pass `product_id` or `sku` which already exists - product will be updated, otherwise - new product will be created.

If you want to update just one product field (e.g. price), just don't send other fields and they will not be changed.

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