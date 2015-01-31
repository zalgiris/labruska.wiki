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
         "images": [{"src": "/e5/ipad.jpg", "w": 800, "h": 600}],
         "price": 800,
         "price_a": 850,
         "base_price": 790,
         "cur": "USD",
         "rank": 1,
         "is_hidden": false
      }
      ...
   ]
}
```
In the request above you might think that product returns full-size image. That's not true. See how to work with [Product&nbsp;Images&nbsp;API](https://github.com/onikonychev/labruska/wiki/Product-Images-API).

### Get By Id and SKU

```coffee
# Single product by Id
products.getById 1, (err, product)->
  console.log product

# Multiple products by Id
products.getByIds [1, 3, 5], (err, products)->
  console.log products

# Single product by SKU
products.getBySKU "apl0192", (err, product)->
  console.log product

# Multiple products by SKU
products.getBySKUs ["apl0192", "apl0195"], (err, products)->
  console.log products
```
### Save or update
Universal method `save` is used. If you pass `product_id` or `sku` which already exists - product will be updated, otherwise - new product will be created.

If you want to update just one product field (e.g. price), just don't send other fields and they will not be changed.

```coffee
product = 
   store_id: 1
   sku: "ph87-13"
   name: "iPhone 6 16 GB"
   attrs:
      type:     "smartphone"
      brand:    "Apple"
      os: "ios"
      screen:   "750x1334"
   images: ["http://apple.com/iphone6.jpg",
            "http://apple.com/iphone6_back.jpg"]
   price: 820
   price_a: 840 # before discount
   base_price: 750 # supplier's price

products.save product, (err, savedProd)->
   console.log savedProd
```

### Delete and hide/show products

```coffee
# Delete single product
products.delete 1, (err, prodId)->
  console.log "Deleted product: #{prodId}"

# Delete multiple products
products.delete [1, 3, 5], (err, prodIds)->
  console.log "Deleted products: #{prodIds.join(",")}"

# Hide single product
products.hide 1, (err, prodId)->
  console.log "Hidden product: #{prodId}"

# Hide multiple products
products.hide [1, 3, 5], (err, prodIds)->
  console.log "Hidden products: #{prodIds.join(",")}"

# Show single product
products.show 1, (err, prodId)->
  console.log "Shown product: #{prodId}"

# Show multiple products
products.show [1, 3, 5], (err, prodIds)->
  console.log "Shown products: #{prodIds.join(",")}"
```

Next: see how to work with [Product Images API](https://github.com/onikonychev/labruska/wiki/Product-Images-API)