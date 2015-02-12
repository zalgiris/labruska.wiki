### Order code

Order Id is auto-incremented, but if you'd like to have custom order codes - generate them when saving the Order. You can also use a wildcard `{ID}` which will be replaced by order id. 

![Orders](https://dl.dropboxusercontent.com/u/4763833/labruska/wiki/orders.png)

### Convert cart to order

Most popular scenario of order creation is a "checkout" step after reviewing the cart. Customer provides some contact information and creates new order.

From the api point of view it looks like this:

```coffee
api = require 'labruska'
cart = api.cart
orders = api.orders

opts = 
   cart_id: 'e2554fe0-b033-11e4-ab27-0800200c9a66'
   store_id: 1
   code: 'MYSTORE-{ID}'
   payment_info: {type: 'cod'}
   shipping_info: {type: 'self delivery'}
   customer_info: {email: 'some@mail.com', name: 'John Doe'}

orders.createFromCart opts, (err, order)->
   console.log order

```