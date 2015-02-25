### Storage for everything
Lookup is a free-form storage of any data that should be maintained in your store: product categories, brands and everything else.

![Lookups](https://dl.dropboxusercontent.com/u/4763833/labruska/wiki/lookup.png)

##### Get methods

```coffee
api = require 'labruska'
lookups = api.lookups

lookups.getByName {store_id: 1, name: "categories"}, (err, lookup)->
   console.log lookup

lookups.getById 15, (err, lookup)->
   console.log lookup
```

##### Save and update methods

```coffee
lookups.save {store_id: 1,
              name: "categories",
              data: ["phones", "tablets"]}, (err, lookup)->
   console.log lookup

lookups.save {id: 15,
              name: "categories",
              data: ["phones", "tablets", "laptops"]}, (err, lookup)->
   console.log lookup
```

##### Delete methods

```coffee
lookups.remove 15, (err)->
   console.log "Lookup 15 has been removed"
```