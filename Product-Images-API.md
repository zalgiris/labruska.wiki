### Auto-resize on product creation

Once you create a product and supply images field, the system automatically creates 10 thumbnails of the following sizes:

      50x50   | 50x50-crop
      100x100 | 100x100-crop
      200x200 | 200x200-crop
      250x250 | 250x250-crop
      400x400 | 400x400-crop
      600x600
      1000x1000

The set of thumbs is configurable (see [system config](#)). The folder where images are stored is configured there as well, you set it on store creation step (see [Installation](https://github.com/onikonychev/labruska/wiki/Installation)) and by default it's `/opt/labruska/images`.

### Crop and non-crop

Thumbs with a suffix `-crop` are centrally cropped. Non-crops just fit the thumb size.

![](https://dl.dropboxusercontent.com/u/4763833/labruska/wiki/crop-and-non-crop.png)

### Using thumbnails on the page

In the product object images are stored as a list of objects like that:
```json
"images": [{"src": "/e5/ipad1.jpg", "w": 800, "h": 600},
           {"src": "/e5/ipad2.jpg", "w": 500, "h": 700}]
```
Value of `src` here is a path from the thumbnail subfolder. If you list your images folder you will see this:

```sh
$ ls /opt/labruska/images
50x50      50x50-crop      100x100      100x100-crop
200x200    200x200-crop    250x250      250x250-crop
400x400    400x400-crop    600x600      1000x1000
orig
```
Each thumb folder has an identical list of files, so the thumbs paths will be like that:
```
/opt/labruska/images/50x50/e5/ipad1.jpg
/opt/labruska/images/100x100-crop/e5/ipad1.jpg
```

Map folder `/opt/labruska/images/` on your server to `/prod-img` and use image srcs:

| Thumb  | Html  |
|---|---|
| ![](https://dl.dropboxusercontent.com/u/4763833/labruska/wiki/thumb-50x50.jpg)  | `<img src="/prod-img/50x50/e5/ipad1.jpg" />`  |
| ![](https://dl.dropboxusercontent.com/u/4763833/labruska/wiki/thumb-100x100.jpg)  | `<img src="/prod-img/100x100/e5/ipad1.jpg" />`  |



### Manipulating product images
#### Set image from public URL

The simplest way for setting product images is supplying the list of image URLs on product creation or updating. Use dropbox, google drive or whatever to host them. Images will be copied to the server folder.

```coffee
product = 
   ...
   name: "iPhone 6 16 GB"
   images: ["http://apple.com/iphone6.jpg",
            "http://apple.com/iphone6_back.jpg"]
   ...
products.save product, (err, savedProd)->
   console.log savedProd
```

#### Set image from local folder

Sure, you can set product images from the local folder as well. It means that your store's admin panel may have a File Upload control which saves image to the temp folder and then you set it to the product. In this case image will be copied to store images folder, thumbnails are created and you can remove it from your temp folder after that.

```coffee
opts =
   product_id: 1
   images: ["/var/temp/images/iphone1.jpg",
            "/var/temp/images/iphone2.jpg"]

# Adds one or multiple images to the product
products.addImagesLocal opts, (err, savedProd)->
   console.log savedProd
```

#### Remove product image

```coffee
# Remove one image
products.removeImage {product_id: 1, index: 0}, (err, savedProd)->
   console.log savedProd

# Remove all images
products.removeAllImages {product_id: 1}, (err, savedProd)->
   console.log savedProd
```

#### Reorder product images

To set the new images order use src values array.

```coffee
opts =
   product_id: 1,
   order: [
      "/e5/ipad3.jpg"
      "/d4/ipad1.jpg"
      "/e5/ipad2.jpg"
   ]

products.reorderImages {product_id: 1, order:}, (err, savedProd)->
   console.log savedProd
```
