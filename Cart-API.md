### Cart methods

```coffee
api = require 'labruska'
cart = api.cart

cart.add {product_id: 1, qty: 1}, (err, allCart)->
  console.log allCart
```