### Utils for e-store routing

Routing functionality is optional, you can create any other routing on your e-store server.
Routing table can store 3 types of routes: PROD (linked to product id), PROD_LIST (for any set of product filters, e.g. product categories or brands) and PAGE (just a path to your template).

![Routes table](https://dl.dropboxusercontent.com/u/4763833/labruska/wiki/routes.png)

##### Sample data:

```
id | type      | route           | product_id | filter           | template       
---|-----------|-----------------|------------|------------------|----------------
1  | PROD      | /phones/iphone6 | 113        |                  | 
2  | PROD      | /tablets/ipad2  | 115        |                  | 
3  | PROD_LIST | /apple          |            | {brand: "apple"} | 
4  | PAGE      | /about          |            |                  | tpl/about.jade
```


### Routes for product categories