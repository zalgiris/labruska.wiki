### Utils for e-store routing

Routing functionality is optional, you can create any other routing on your e-store server.
Routing table can store 3 types of routes: PROD (linked to product id), PROD_LIST (for any set of product filters, e.g. product categories or brands) and PAGE (just a path to your template).

![Routes table](https://dl.dropboxusercontent.com/u/4763833/labruska/wiki/routes.png)

#### Routes for product categories

This is a universal way to map your categories, brands or any other filters to the URL.

```json
{
   "type"   : "PROD_LIST",
   "route"  : "/catalog/tablets/apple",
   "filter" : {"brand": "apple", "category" : "tablets"},
   "title"  : "Apple tablets"
}
```

#### Routes for products

To make your product URLs SEO friendly create a route for each product like that:

```json
{
   "type"       : "PROD",
   "route"      : "/catalog/tablets/apple/ipad-mini-16gb-wifi",
   "product_id" : 28
}
```

#### Routes for static pages

Why don't you map all your static pages in the routes as well? It'll allow you to add static pages without server restarting.

```json
{
   "type"     : "PAGE",
   "route"    : "/about",
   "template" : "templates/about.jade",
   "title"    : "About Us"
}
```

### Methods

```coffee
api = require 'labruska'
routes = api.routes

# Save or update route. If id is not passed - new route is created.
route =
   type: "PROD"
   route: "/catalog/tablets/apple/ipad-mini-16gb-wifi",
   product_id : 28
   store_id: 1
   
routes.save route, (err, savedRoute)->
   console.log savedRoute

# Get by URL
routes.getByURL "/catalog/tablets/apple", (err, route)->
   console.log route

# Get by Id
routes.getById 1, (err, route)->
   console.log route

```