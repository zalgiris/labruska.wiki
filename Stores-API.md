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

```