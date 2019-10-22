## Making our own style json

Instead of manipulating a style object we can also make our own style json. 


## The style

The map style itself is written as rules which define its visual appearance using the Mapbox GL Style Specification. It specifies:

* What data to draw: [Sources](#sources)
* What order to draw the data in: [Layers](#layers)
* How to style the data when drawing it: [Layers](#layers)
* Which fonts and icons to use: [Glyphs & Fonts](#glyps--fonts),   [Sprites & Icons](#sprites--icons)

This is the basics of a style:

```js
var mystyle = {
    "version": 8,
    "name": "Mijn eigen Stijl",
    "sprite": "url",
    "glyphs": "url/{fontstack}/{range}.pbf",
    "sources": {...},
    "layers": [...]
}
```
:arrow_forward: Create a style object in your JavaScript `main.js` file. 

The 2 most important for now are the `sources` and the `layers`. The sources tell us where our data is coming from. Vector Tiles or GeoJSON data for example. By setting `layers` we can style every separate layer available in the vector tiles and assigning it colours etc. 

In order to use this we need to create a style object in JavaScript and add it to the map definition, instead of the mapbox url. We can also remove the access token now. 

```js
var map = new mapboxgl.Map({
        container: 'map',
        style: mystyle,
        hash: true,
        zoom: 11,
        pitch: 60,
        bearing: 62.4,
        center: [ 4.8, 52.4]
    });
```

:arrow_forward: Change the mapbox url style into your own style object

:arrow_forward: Remove your mapbox access token.

## Sources

For now we start with 1 source, namely our vector tiles that are hosted by PDOK:

```
"sources": {
    "pdok":{
        "type": "vector",
        "tiles":  ["http://geodata.nationaalgeoregister.nl/beta/topotiles/{z}/{x}/{y}.pbf"]
    }
},
```

:arrow_forward: Add this source to your `style` object.

:information_source: The source name we give to it is `pdok` 

:information_source: The type of source is `vector` and the url to the tiles is given. 

## Layers

Next we can create layers, accordingly on what layers are available in the vector data. The first layer is a background layer with the background fill color white. Then we call a `admin` layer which is available in the vector tiles. We apply a filter to the layer in order to get only the province boundaries. 

```
"layers":[ 
        { 
            "id":  "background",
            "type": "background",
            "paint": {
                "background-color":"#FFFFFF"
                }
        },
        {
            "id": "admin",
            "type": "fill",
            "source": "pdok",
            "source-layer": "admin",
            "maxzoom": 22,
            "minzoom": 0,
            "filter": ["==", "lod1", "province"],
            "paint": {
                "fill-color" :"#54D8CC",
                "fill-outline-color": "#ffffff"
            }
        }
    ]
```

:arrow_forward: Add these `layers` to your `style` object.

:information_source: The `"id"` is a custom name you give to the layer. You can give it any name you like.

:information_source: The `"source"` is the name of the source provided in the beginning of the style object. We called it `"pdok"`.

:information_source: The `"source-layer"` is the name of the data layer in the vector tiles. This information is fixed. We provided all the names of the layers for you already. A bit further on we will explain how you can request the vector tile information. 

:information_source: `"type"` is the rendering type of the layer. It can be one of `fill`, `line`, `symbol`, `circle`, `fill-extrusion`, `raster` or `background`. 

:information_source: `"paint"` Default paint properties for this layer.

There are more options you can give to a layer. For example:

 - filter
 - minzoom
 - maxzoom


We can go on and on with adding layers.

:arrow_forward: Have a look at http://geodata.nationaalgeoregister.nl/beta/topotiles-viewer/styles/achtergrond.json to see a complete styling JSON for getting a map of the Netherlands. 

:arrow_forward: Also have a look at the [PDOK Vector Tile documentation](https://github.com/PDOK/vectortiles-bgt-brt ) on how the vector tile set is build up.

![pdok tiles 1](https://github.com/PDOK/vectortiles-bgt-brt/raw/master/img/schema_1.png)
![pdok tiles](https://raw.githubusercontent.com/PDOK/vectortiles-bgt-brt/master/img/schema_2.png)

## Adding a GeoJSON
We can add multiple sources to our style spec. Let's add some points from the GeoJSON. 

### Make a GeoJSON

:arrow_forward: In the `main.js` make a GeoJSON object

```js

// Make a GEOJSON
var wurjson = {
    "type": "FeatureCollection",
    "name": "15yrMGI",
    "crs": { "type": "name", "properties": { "name": "urn:ogc:def:crs:OGC:1.3:CRS84" } },
    "features": [
        { "type": "Feature", "properties": { "fid": 0, "height": 60 }, "geometry": { "type": "Point", "coordinates": [5.66647, 51.98514] } },
        { "type": "Feature", "properties": { "fid": 1, "height": 45 }, "geometry": { "type": "Point", "coordinates": [5.66801, 51.9864] } },
        { "type": "Feature", "properties": { "fid": 2, "height": 100 }, "geometry": { "type": "Point", "coordinates": [5.66361, 51.98531] } },
        { "type": "Feature", "properties": { "fid": 3, "height": 30 }, "geometry": { "type": "Polygon", "coordinates": [[[5.66554, 51.98675], [5.66832, 51.9875], [5.66778, 51.98825], [5.66602, 51.98779], [5.66591, 51.98784], [5.66501, 51.98758], [5.66498, 51.98753], [5.66554, 51.98675]]] } }
    ]
};
```


:arrow_forward: Add a extra source to your style object:

```
"sources": {
    "pdok":{
        "type": "vector",
        "tiles":  ["http://geodata.nationaalgeoregister.nl/beta/topotiles/{z}/{x}/{y}.pbf"]
    },
    "geojsonData":{

    }
},
```


##  Fill-Extrusion

Do you want this cool 3D effect? This is called `fill-extrusion`.

A fill-extrusion is only possible on polygons! 

The type of layer is `fill-extrusion`:

```
{
    "id": "building_extrusion",
    "type": "fill-extrusion",
    "source": "pdok",
    "source-layer":"urban",
    "maxzoom": 22,
    "minzoom": 11,
    "paint": {
        "fill-extrusion-height": 20,
        "fill-extrusion-color": "#f37788",
        "fill-extrusion-opacity": 0.9
    }
}
```

:arrow_forward: Try to get one or more layers in fill-extrusion. (extrusion == 2,5D )


## Make a beautiful map visualization. 

:arrow_forward: Try adding more layers, like roads and buildings. Change the colors and make your own map! 

Change your map settings so you get a nice view. Change colors, add extrusions and layers. Also see if you can use filters.

:link: Make use of the Mapbox style spec: https://www.mapbox.com/mapbox-gl-js/style-spec/ 

:link: Mapbox also provides a lot of examples: https://www.mapbox.com/mapbox-gl-js/example/simple-map/



## Some styling tips.

* The order of the layers in your `style` is the order of drawing. So first defined layer, "background", is drawn first, the next layer is drawn on top, etc. 
* The labels placing priority is also dependend on the layer order. Layers at the top have less drawing priority, layers at the bottom of the file have more drawing priority!  
* Is your map slow? Check out :link: [Improve the performance of your MapboxGL map](https://www.mapbox.com/help/mapbox-gl-js-performance/)
* Using a lot a fill-extrusions will also make your map slow. 



## Glyphs & Fonts

In order to add labels we need a font. Fonts have also to be converted to `pbf`, in order to render them with WebGL, these are called Glyphs. Mapbox provides some fonts glyphs but then there are also some open source alternatives and of course we can host them ourselves. (see Advanced [[Glyps]], [[Fonts]])

We add the `glyphs` reference at the top of our style specification. 

```js
{
    "version": 8,
    "name": "Mijn eigen Stijl",
    "sprite": "url",
    "glyphs": "url/{fontstack}/{range}.pbf",
    "sources": {...},
    "layers": [...]
}
```

Using Mapbox fonts is possible by adding the glyphs to the style.json:

    "glyphs": "mapbox://fonts/openmaptiles/{fontstack}/{range}.pbf",

But you do need your mapbox access token again. 

If you do not want to depend on the Mapbox token we can use free providers or make our own. For example using fonts from openmaptiles:

    "glyphs": "http://fonts.openmaptiles.org/{fontstack}/{range}.pbf",

In the advanced tutorial [[Glyphs]] you can learn how to transform you own font to pbf range. 

Now we can add a label layer of type `symbol` :

```json
{
    "id": "high_prior_labels",
    "type": "symbol",
    "source": "pdok",
    "source-layer": "label",
    "maxzoom": 20,
    "minzoom": 5,
    "filter": ["==", "z_index", 1000000],
    "layout": {
        "visibility": "visible",
        "symbol-placement": "point",
        "symbol-avoid-edges" : false,
        "text-field":"{name}",
        "text-font": ["Open Sans Regular"],
        "text-size": 20,
        "text-max-width": 5,
        "text-anchor": "center",
        "text-line-height": 1,
        "text-justify": "center",
        "text-padding": 20,
        "text-allow-overlap": false
    },
    "paint":{
        "text-opacity": 1,
        "text-color": "#535353"
    }
}
```

There are a lot of options to style your labels. Have a look at :https://www.mapbox.com/mapbox-gl-js/style-spec#layers-symbol 

The most important is `"text-field" : "{name}"`. This takes the `name` attribute to assign the label text.

Then `"text-font":"["Open Sans Regular"]` gets the Open Sans font which is available at our glyphs link.

`"text-size"` and `"text-color"` are also very important! 

:arrow_forward: Add labels to your map! Use the PDOK labels. In the [PDOK vector Tile Documentation](https://github.com/PDOK/vectortiles-bgt-brt) you can find the layer name. 


### Glyph sources:

[Mapbox Fonts]()

    "glyphs": "mapbox://fonts/openmaptiles/{fontstack}/{range}.pbf",

[Open map tiles Glyphs](https://github.com/openmaptiles/fonts)

    "glyphs": "http://fonts.openmaptiles.org/{fontstack}/{range}.pbf",

    "glyphs" : "https://free.tilehosting.com/fonts/{fontstack}/{range}.pbf?key={key}"

[Maptiler](https://cloud.maptiler.com/maps/basic/)

    "glyphs" : "https://maps.tilehosting.com/fonts/{fontstack}/{range}.pbf.pict?key=ownkey"


## Sprites & Icons

A sprite is a single image containing all icons included in a style. Sprites are often used in web development and even video games to improve performance. By combining lots of small images into a single image (sprite), you can reduce the number of requests needed to fetch all the images, improving performance and making your map faster.

:link: https://www.mapbox.com/help/define-sprite/
:link: https://www.mapbox.com/mapbox-gl-js/style-spec/#sprite

Your style requires the image sprites used for patterns and icons.

    "sprite": "http://openmaptiles.org/sprites/"

The link contains 2 files:

* a png file with the images
* a json file with the x and y location and reference name to the images. 

The 2 files have the same file name. 

Example of an icon in the `json` file: 

```
"airport-15": {
  "width": 42,
  "height": 42,
  "x": 76,
  "y": 300,
  "pixelRatio": 2,
  "visible": true
}
```
This means that you can reference an icon by name, such as "airport-15", and our map renderer will reference the JSON file to get data about the icon and then only show the sprite at that specific icon.

In order to create your own sprites and self-host them via HTTP, you need to use the spritezero-cli. See the advanced [[Sprite]] tutorial to make them yourself. 

For now we can use the OpenMaptile sprites. If you have a look at the
[Openmaptiles Github](https://github.com/openmaptiles/klokantech-basic-gl-style) you can find the available icons and their reference name. 

Use this sprite source in your `style.json`: 

    "sprite": "https://openmaptiles.github.io/klokantech-basic-gl-style/sprite"


To make a icon in your map we need a layer with type `symbol`:

 ```json
 {
    "id": "poi-park",
    "type": "symbol",
    "source": "oms",
    "source-layer": "poi",
    "minzoom": 15,
    "filter": [
        "all",
        [
            "==",
            "$type",
            "Point"
        ],
        [
            "in",
            "subclass",
            "park",
            "playground"
        ]
    ],
    "layout": {
        "icon-image": "playground_11",
        "text-padding": 2,
        "text-font": [
            "Lato"
        ],
        "text-anchor": "center",
        "text-field":"{name}",
        "text-offset": [
            0,
            0.6
        ],
        "text-size": 12,
        "text-max-width": 9
    },
    "paint": {
        "text-halo-blur": 0.5,
        "text-color": "#79906c",
        "text-halo-width": 1,
        "text-halo-color": "#ffffff"
    }
},
```
:information_source: In the `layout` we specify the `"icon-image"` to use. This is the reference name that is defined in the sprite.json file. 


### Sprite sources:

[Openmaptiles](https://github.com/openmaptiles/klokantech-basic-gl-style)

    "sprite": "https://openmaptiles.github.io/klokantech-basic-gl-style/sprite"

[Maptiler](https://cloud.maptiler.com/maps/basic/)

    "sprite": "https://maps.tilehosting.com/styles/basic/sprite"

