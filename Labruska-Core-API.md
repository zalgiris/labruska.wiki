Labruska API is a powerful node.js based engine for enterprise e-commerce solutions.

### Multi tenancy
Labruska allows you to host multiple e-stores on the same server with a single database.
Multi-tenancy is organized in shared-schema mode. Each table has a **store_id** field.

## Stores
Each store is identified by one primary domain and multiple optional ones. Store settings such as addresses, payment/shipping is stored in the `settings` field.

![Store](https://lh6.googleusercontent.com/W7Ebftb4aJTKHj4dRHzeAI0xumgZ9a5lOFN6fed3d0ztoYzFrsdApkYcwkjo_-TJ2Ewq7gRenRM=w1814-h1078)

#### Methods

```coffee
api = require 'labruska-core'
stores = api.stores

#GET methods
stores.getIdByDomain "mystore.com", (err, store_id)->
  console.log "store_id: #{store_id}"

stores.getByDomain "mystore.com", (err, store)->
  console.log "store object: #{JSON.stringify(store)}"

stores.getById 1, (err, store)->
  console.log "store object: #{JSON.stringify(store)}"

#SET methods

# Update store. Domains, name or settings can be updated.
# Missing fields are ignored.
stores.update {
         store_id: 1
         name: "New store name"
         settings: {address: "New store address"}
       }, (err, store)->
  console.log "updated store object: #{JSON.stringify(store)}"

# Store activation or deactivation
stores.activate store_id, (err, store)->
stores.deactivate store_id, (err, store)->

```



