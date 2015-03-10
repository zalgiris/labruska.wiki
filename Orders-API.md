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
   shipping_info: {type: 'self delivery', cost: 0}
   customer_info: {email: 'some@mail.com', name: 'John Doe'}

orders.createFromCart opts, (err, order)->
   console.log order

# Output:
{
  "id": 120,
  "store_id": 1,
  "code": "MYSTORE-120",
  "items": [{
        "id": 1
        "qty": 1,
        "product": {
           "id": 10,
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
   }],
   "status": "CREATED",
   "total_price" : 800,
   "total_price_a": "850",
   "payment_info": {"type": "cod"},
   "shipping_info": {"type": "self delivery", "cost": 0},
   "customer_info": {"email": "some@mail.com", "name": "John Doe"}
}
```

### Manual order creation

```coffee
opts = 
   store_id: 1
   code: 'MYSTORE-{ID}'
   items: [
     { qty: 1, product_id: 10 },
     { qty: 3, product_id: 23 }
   ]
   payment_info: {type: 'cod'}
   shipping_info: {type: 'self delivery', cost: 0}
   customer_info: {email: 'some@mail.com', name: 'John Doe'}

orders.create opts, (err, order)->
   console.log order
```

### Updating order
##### Updating item quantity
```coffee
opts = 
   order_id: 10
   items: [ { id: 1, qty: 5 } ]
orders.update opts, (err, order)->
   console.log order
```

##### Updating product price for item
```coffee
opts = 
   order_id: 10
   items: [ { id: 1, product: {price: 300} } ]
orders.update opts, (err, order)->
   console.log order
```

##### Adding items to order
```coffee
opts = 
   order_id: 10
   items: [ { qty: 1, product_id: 11 } ]
orders.addItems opts, (err, order)->
   console.log order
```

##### Removing items from order
```coffee
opts = 
   order_id: 10
   items: [ { id: 1 }, { id: 2 } ]
orders.removeItems opts, (err, order)->
   console.log order
```

##### Changing order status
```coffee
opts = 
   order_id: 10
   status: "Cancelled"
orders.update opts, (err, order)->
   console.log order
```

### Removing order
```coffee
orders.remove ORDER_ID, (err)->
   console.log "Order removed"
```