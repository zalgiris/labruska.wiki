Labruska API is a powerful node.js based engine for enterprise e-commerce solutions.

### Usage examples

##### Get products by filter

```coffee
api = require 'labruska'

opts = 
   store_id: 1
   attrs:
      type:     "tablet"
      brand:    ["Apple", "Samsung"]
      platform: "ios"
  page: 1
  perpage: 50
      
api.products.list opts, (err, products)->
   console.log products

```



### Multi tenancy
Labruska allows you to host multiple e-stores on the same server with a single database.
Multi-tenancy is organized in shared-schema mode. Each table has a **store_id** field.