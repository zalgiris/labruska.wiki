Labruska API is a powerful node.js based engine for enterprise e-commerce solutions.

### Multi tenancy
Labruska allows you to host multiple e-stores on the same server with a single database.
Multi-tenancy is organized in shared-schema mode. Each table has a **store_id** field.

## Stores
Each store is identified by one primary domain and multiple optional ones. Store settings such as addresses, payment/shipping is stored in the `settings` field.

![Store](https://lh6.googleusercontent.com/W7Ebftb4aJTKHj4dRHzeAI0xumgZ9a5lOFN6fed3d0ztoYzFrsdApkYcwkjo_-TJ2Ewq7gRenRM=w1814-h1078)

## Methods

```coffee
api = require 'labruska-core'

api.stores.getIdByDomain "mystore.com", (err, store_id)->
 console.log "Store Id is: #{store_id}"
```



