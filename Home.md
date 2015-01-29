### Just a backend
Labruska API is a powerful Node.js/Postgresql based engine for light or enterprise e-commerce. Labruska allows you to host multiple e-stores on the same server with a single database.
Multi-tenancy is organized with shared-schema mode. Each table has a **store_id** field.

##### Plug it in to your website
You are free to host your e-store on any Node.js web server or plug it in to your existing website.

### Usage examples

##### Get products with filter

```coffee
api = require 'labruska'

opts = 
   store_id: 1
   attrs:
      type:     "tablet"
      brand:    ["Apple", "Samsung"]
      os:       "ios"
  page: 1
  perpage: 50
      
api.products.list opts, (err, products)->
   console.log products
```

##### Create product

```coffee
opts = 
   store_id: 1
   sku: "ph87-13"
   name: "iPhone 6 16 GB"
   attrs:
      type:     "smartphone"
      brand:    "Apple"
      platform: "ios"
      screen:   "750x1334"
  images: ["http://apple.com/iphone6.jpg",
           "http://apple.com/iphone6_back.jpg"]
  price: 820
  price_a: 840 # before discount
  base_price: 750 # supplier's price

api.products.createOrUpdate opts, (err, savedProd)->
   console.log savedProd
```
See full API in the [wiki pages](https://github.com/onikonychev/labruska/wiki).

