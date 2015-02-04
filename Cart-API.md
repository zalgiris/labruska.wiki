### Carts for authenticated and non-authenticated users

If user is **not authenticated yet**, cart is identified by session_id. Use any session mechanism, for example [expressjs session](https://github.com/expressjs/session).

If user is **authenticated**, cart is identified by customer_id and can be accessed from any computer. 

### Methods
##### Get methods

```coffee
api = require 'labruska'
cart = api.cart

cart.add {product_id: 1, qty: 1}, (err, allCart)->
  console.log allCart
```

```coffee
cart.add {product_id: 1, qty: 1}, (err, allCart)->
  console.log allCart
```