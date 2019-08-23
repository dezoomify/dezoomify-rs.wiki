This page describes how to use the tool, following a concrete example.

We are trying to dezoomify [this image](http://www.asmilano.it/Divenire/document.htm?idDoc=10637440&idUa=10637439&first=0&last=0), and we already found a single tile URL using [our browser's dev tools](https://developers.google.com/web/tools/chrome-devtools/network/):

```
http://www.asmilano.it/fast/iipsrv.fcgi?FIF=/opt/divenire/files/./tifs/05/36/536765.tif&JTL=7,2423
```

## Stage 1: Find the meta-information associated to your zoomable image

Here is the information we need to find:
 - the high-resolution image dimensions (width and height in pixels)
 - the dimensions of the small image tiles (width and height in pixels)

There are several methods for this, depending on the zoomable image service. In your case, the `iipsrv.fcgi` in the URL leads us to the [IIP image server](https://iipimage.sourceforge.io/) 
that supports the [IIIF protocol](https://iiif.io/api/image/2.1/). Reading its documentation, you see that you can get the meta-information by constructing an url ending in `info.json`, in your case : 

```
http://www.asmilano.it/fast/iipsrv.fcgi?IIIF=/opt/divenire/files/./tifs/05/36/536765.tif/info.json
```

Loading this URL, you get the information you need to construct the URL in stage 2:

```json
{
  "@context" : "http://iiif.io/api/image/2/context.json",
  "@id" : "http://www.asmilano.it/fast/iipsrv.fcgi?IIIF=/opt/divenire/files/./tifs/05/36/536765.tif",
  "protocol" : "http://iiif.io/api/image",
  "width" : 15001,
  "height" : 48002,
  "tiles" : [
     { "width" : 512, "height" : 512, "scaleFactors" : [ 1, 2, 4, 8, 16, 32, 64, 128 ] }
  ],
  "profile" : [
     "http://iiif.io/api/image/2/level1.json",
     { "formats" : [ "jpg" ],
       "qualities" : [ "native","color","gray" ],
       "supports" : ["regionByPct","sizeByForcedWh","sizeByWh","sizeAboveFull","rotationBy90s","mirroring","gray"] }
  ]
}
```

## Stage 2: construct the URL template

Here, you need to either know or guess the the URL format for the tiles. In our case, as we have seen before, we are lucky enough to have access to the documentation of the [IIIF URL format](https://iiif.io/api/image/2.1/#image-request-uri-syntax) which is supported by our server. In the documentation, the url format is described as : 

```
{scheme}://{server}{/prefix}/{identifier}/{region}/{size}/{rotation}/{quality}.{format}
```

Using the information acquired in stage 1, we can construct the url for our case: 

```
http://www.asmilano.it/fast/iipsrv.fcgi?IIIF=/opt/divenire/files/./tifs/05/36/536765.tif/{{x}},{{y}},512,512/512,512/0/native.jpg
```

This will return a single 512 x 512 tile taken at position `{{x}}`, `{{y}}` in the image.

## Stage 3: create a `tiles.yaml` file

We start by copy-pasting the [`example.yaml`](https://github.com/lovasoa/dezoomify-rs/blob/master/example.yaml) file, and then we modify it:

 * We set `url_template` to the url pattern we found in step 2
 * We set the variables according to what we got in step 1
 * We set `Referer` to the URL of the initial web page on which we found the zoomable image.

This gives us the following file:

```yaml
url_template: "http://www.asmilano.it/fast/iipsrv.fcgi?IIIF=/opt/divenire/files/./tifs/05/36/536765.tif/{{x}},{{y}},512,512/512,512/0/native.jpg"

variables:
  - name: x
    from: 0
    to: 15001 # Image width, taken from stage 1
    step: 512 # Tile width, taken from stage 1

  - name: y
    from: 0
    to: 48002 # Image height
    step: 512 # Tile height

headers:
  Referer: "http://www.asmilano.it/Divenire/document.htm?idDoc=10637440&idUa=10637439&first=0&last=0"
```

In other cases, the expected `x` and `y` values in the template URLs must refer to the row and column of the tile instead of the position of the tile inside the image. Here is an example for a 6824 x 17025 image with a tile size of 256 x 256:

```yaml
url_template: "http://0.tiles.dx.artsmia.org/1743/7/{{x/256}}/{{y/256}}.jpg"

variables:
  - name: x
    from: 0
    to: 6824 # Image width, taken from stage 1
    step: 256 # Tile width, taken from stage 1

  - name: y
    from: 0
    to: 17025 # Image height
    step: 256 # Tile height
```

Notice how we divided `x` and `y` by the tile size in the URL template in order to get the column and row number.

## Stage 4: launch dezoomify-rs

Open a terminal and launch:

```
dezoomify-rs tiles.yaml result.jpg
```

Where:
 * `dezoomify-rs` is the path to which you downloaded [the executable file for your platform](https://github.com/lovasoa/dezoomify-rs/releases/latest),
 * `tiles.yaml` is the path to which you saved the file created in the previous step.
 * `result.jpg` is the path to the image file you want to create. 

Then just wait for the program to finish (this can take some time if the number of tiles to download is large), and open `result.jpg`: your image should be there !