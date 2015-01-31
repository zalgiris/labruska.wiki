### Auto-resize on product creation

Once you create a product and supply images field, the system automatically creates 10 thumbnails of the following sizes:
- 50x50   | 50x50-crop
- 100x100 | 100x100-crop
- 200x200 | 200x200-crop
- 250x250 | 250x250-crop
- 400x400 | 400x400-crop
- 600x600
- 1000x1000

The set of thumbs is configurable (see [system config](#)). The folder where images are stored is configured there as well, you set it on store creation step (see [Installation](https://github.com/onikonychev/labruska/wiki/Installation)) and by default it's `/opt/labruska/images`.