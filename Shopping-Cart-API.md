### Cart and authentication

Shopping cart is identified by **cart_id**. This is free-form string identifier. Generate this ID somehow in your application and bind it to user's session. For non-authenticated users save cart_id in session container. Use any session mechanism, for example [expressjs session](https://github.com/expressjs/session).

For authenticated users store cart_id in customer table.

### Methods
##### Get cart summary

This could be used for rendering cart label at the top of the screen
(e.g.&nbsp;CART:&nbsp;2&nbsp;items&nbsp;($75))
```coffee
api = require 'labruska'
cart = api.cart

cart_id = 'e2554fe0-b033-11e4-ab27-0800200c9a66'

cart.getSummary cart_id, (err, cartSummary)->
  console.log cartSummary
```
OUTPUT:
```json
{
   "size": 2,
   "totalCost": 75
}
```

##### Get cart full info

```coffee
cart.getAll cart_id, (err, cartContents)->
  console.log cartContents
```
OUTPUT:
```json
{
   "size": 1,
   "totalCost": 15,
   "items": [
     {
        "qty": 1,
        "product": {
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
           "cur": "USD"
         }
      }
   ]
}
```

```coffee
cart.add {product_id: 1, qty: 1}, (err, allCart)->
  console.log allCart
```