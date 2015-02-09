### Cart and authentication

Shopping cart is identified by **cart_id**. This is free-form string identifier. Generate this ID somehow in your application and bind it to user's session. For non-authenticated users you can use Session ID as a cart_id. Use any session mechanism, for example [expressjs session](https://github.com/expressjs/session).

For authenticated users store cart_id in customer table.

### Methods
##### Get methods

```coffee
api = require 'labruska'
cart = api.cart

SESSION_ID = 'h34i2b4h3423'

cart.getSummary SESSION_ID, (err, cartSummary)->
  console.log cartSummary
```
OUTPUT:
```json
{
   size: 2,
   totalCost: 1200
}
```

```coffee
cart.add {product_id: 1, qty: 1}, (err, allCart)->
  console.log allCart
```