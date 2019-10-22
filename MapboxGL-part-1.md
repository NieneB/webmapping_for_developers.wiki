# MapboxGL.js

Mapbox GL JS is a JavaScript library that uses WebGL to render interactive maps from vector tiles and Mapbox styles. Different from Leaflet, we now need Vector Tiles **AND** a map style. The vector tiles come without styling so we need to solve this on the client side. 

### Vector Tiles

[Vector tiles](https://docs.mapbox.com/help/glossary/vector-tiles/
) are a way to deliver geographic data in small chunks to a browser or other client app. Vector tiles are similar to raster tiles but instead of raster images the data returned is a vector representation of the features in the tile. 

Vector tiles make huge maps fast while offering full design flexibility. They are the vector data equivalent of image tiles for web mapping, applying the strengths of tiling – developed for caching, scaling and serving map imagery rapidly – to vector data.

Vector tiles have two important advantages over fully rendered image tiles:

* Styling - as vectors, tiles can be styled when requested, allowing for many map styles on global data
* Size - vector tiles are really small, enabling global high resolution maps, fast map loads, and efficient caching

As the name suggests, vector tiles contain vector data instead of the rendered image. They contain geometries and metadata – like road names, place names, house numbers – in a compact, structured format. Vector tiles are rendered only when requested by a client, like a web browser or a mobile app. Rendering happens in the client.

![](img/square-of-math.gif)

### We will work with the Protocol buffers (Mapbox) standards 

Mapbox have defined an open standard for vector map tiles called ["vector-tile-spec"](https://github.com/mapbox/vector-tile-spec) which uses [Google protocol buffers](https://developers.google.com/protocol-buffers) for space-efficient data serialisation. Web Mercator is the projection of reference, but vector tiles may be used to represent data with any projection and tile extent scheme. It is also tied to the Mapnik rendering engine, using a "serialized version of the internal data that Mapnik uses".

More about mapbox vector tile: https://www.mapbox.com/vector-tiles/specification/

### Vector Tile Providers

Mapbox provides some basic styles and tiles. You can start using Mapbox services for free. But when hosting a lot of your data on their services or using their service for commercial goals Mapbox has a pricing plan.

Mapbox also offers the Mapbox Studio's style editor. A user interface where you can define your map style. Behind the scenes, Studio creates the style.json and hosts it on the Mapbox Styles API when published. This style is then accessible via endpoint to add to your map. If you are interested have a look at [Mapbox](https://www.mapbox.com/)

In the next step we will learn how to use the Mapbox GL.js library without the Mapbox token! We will use alternative tile providers and learn how to manipulate the style with JavaScript at the client side. 

Alternative Tile providers:

* [Mapbox Studio](https://www.mapbox.com/mapbox-studio/)
* [Open Maptiles](https://openmaptiles.org/)
* [Maptiler](https://www.maptiler.com/)
* [ESRI](http://blogs.esri.nl/de-topografische-basiskaart-een-vertrouwd-beeld-met-nieuwe-technologie/)
* [PDOK Kadaster beta](https://github.com/PDOK/vectortiles-bgt-brt)
* [Gemeente Amsterdam beta](https://api.data.amsterdam.nl/api/) 
* [Webmapper Cartiqo beta](https://cartiqo.nl/)

### Making Vector Tiles

Making your own tiles is possible. You can find a list of all tile generators [here](https://github.com/mapbox/awesome-vector-tiles). 

From experience we tried the following command line tools. In the table of contents you can see a small overview of some of these things to get you started. 

* [Tippecanoe](https://github.com/mapbox/tippecanoe) from Mapbox
* [T-rex](https://github.com/t-rex-tileserver/t-rex) from Pirmin Kalberer
* [Tegola](https://tegola.io/) from Go-spatial

Online hosting: 

* [Mapbox Studio](https://www.mapbox.com/)
* [MapTiler](https://www.maptiler.com/)

Hosting 

* [Geoserver](https://docs.geoserver.org/stable/en/user/extensions/vectortiles/)
* [OpenMapTilse Server](https://openmaptiles.com/server/) from MapTiler

### Cartiqo

For this workshop we use the Vector Tiles of Cartiqo.

[Cartiqo](https://cartiqo.nl/) is a vector tile map developed by Webmapper. Cartiqo is a Vector Tile product based on open source geo data of the Netherlands. It provides a full and detailed map of the Netherlands customizable to your own likes. It is recently moved to [Maptiler](https://maptiler.nl/) for hosting. 

Have a look at the [documentation](https://github.com/webmapper/cartiqo-documentation)

The vector tiles come with 3 basic styles provided. 

* Dark
* Light
* Topography

![img](img/cartiqo_schema.png)


### Setting up the basics

We will start with the most basic form of using MapboxGL.js using  already provided styles and tiles from Cartiqo. In order to use the MapTiler maps we need a MapTiler account. 

:arrow_forward: Go to Maptiler.nl and create an account. 

During the workshop we will work with a simple HTML page example. The examples can also be found in the git repository. Feel free to set up a folder and structure for yourself or work in any framework you'd like. 

>For this workshop, we assume you already know HTML,CSS and some JavaScript. If not see this [Workshop Vector Tiles](https://github.com/NieneB/aeres_workshop/wiki) workshop. This is almost the same workshop but includes more explanation about the basic concepts of HTML, CSS and JavaScript. 

:arrow_forward: Create a basic HTML document. 

``` html
<!DOCTYPE html>
  <html>
    <head>
      <title> My title </title>
    </head>
  <body>
    <H1>Example</H1>
  </body>
</html>
```

## Setting up MapboxGL.js

:arrow_forward: Go to https://docs.mapbox.com/mapbox-gl-js/overview/ to use the latest hosted version of MapboxGL.js. We also need the CSS.

``` html
<script src='https://api.tiles.mapbox.com/mapbox-gl-js/v1.4.1/mapbox-gl.js'></script>
<link href='https://api.tiles.mapbox.com/mapbox-gl-js/v1.4.1/mapbox-gl.css' rel='stylesheet' />
```

We will need a `<div>` were our map will be placed. 

:arrow_forward: Place a `<div>` with an `id="map"` in the  `<body>` 

``` html
<div id="map"></div>
```

The map needs a height and width in order to be seen. Add a bit of CSS to the HTML document. The following is sufficient: 

``` css
#map { 
  height: 500px; 
  width:100%;
} 
```

## Creating our first map

Initialize a map creating a `mapboxgl.Map`instance. Also use the [Mapbox-gl-js API](https://docs.mapbox.com/mapbox-gl-js/api/#map) documentation.

:arrow_forward: Go to your  Maptiler.nl account. 

:arrow_forward: Get the url for the NL Cartiqo Topo map in vector style. It will look something like this:

https://api.maptiler.com/maps/96f41b36-a033-4b38-9f22-e2f64fb3868e/style.json?key=<yourkey>

:arrow_forward: Use the following code to create your first map:

```js
let map = new mapboxgl.Map({
      container: 'map',
      style: 'https://api.maptiler.com/maps/96f41b36-a033-4b38-9f22-e2f64fb3868e/style.json?key=<>',
      hash: true,
      zoom: 11,
      pitch: 60,
      bearing: 62.4,
      center: [4.8, 52.4],
      attributionControl: false
    });
```

:information_source: `new mapboxgl.Map({...});` creates a mapbox GL map! 

:information_source: `container: "map"` places the map in our `<div id="map">` object from the HTML. 

:information_source: `hash: true` puts the #location in the URL of our map. With `/zoom/lat/long/bearing/pitch`. See what happens to the URL of your map when you pan around. 

:information_source: The options `zoom`,`pitch` , `bearing` and `center` set the starting position of our map when opening it the first time. Now pointing to Amsterdam. 

:information_source: `style: 'https://api.maptiler.com/maps/96f41b36-a033-4b38-9f22-e2f64fb3868e/style.json?key=<>'` is the mapbox url for the tiles, style, fonts and Glyphs! . 

A **Mapbox style** contains all the elements we need for a map:

- The source like the Vector Tiles
- Styling information per **style layer**
- Fonts, Sprites and Glyphs

![](img/tiles_styles_sprites_glyphs.png)

## Changing Map options

MapboxGL.js offers us a whole range of map options. Have a look at the [documentation](https://docs.mapbox.com/mapbox-gl-js/api/#map) 
Mapbox has some specific webGL options. Like rotating and tilting the map. 

The same as for our Leaflet map:

:arrow_forward: Change the center coordinates, zoom level and the bounds. For example, focus the map on a company you work for. (or use you home address).

:information_source: Looking for a specific place to centre on? Find your coordinates here: [mapcoordinates.net](http://www.mapcoordinates.net/en)

:information_source: The `minZoom` and `maxZoom` restrict the map from zooming in or out further then those zoom levels. If you want to know how far "zoomed" in you are, have a look at [this description](https://wiki.openstreetmap.org/wiki/Zoom_levels) of scales and examples about zoom levels. 

:information_source: The `maxBounds` are the coordinates of a bounding box to which the user is restricted. Check the [latlngbounds](https://leafletjs.com/reference-1.5.0.html#latlngbounds) documentation. :link: Finding easy creation of bounding boxes at: https://boundingbox.klokantech.com/


> ###  :bangbang: Tip!  
> Using these kind of map options, limits the use of the map to a great extent! When using a paid subscription plan on a tile provider this can be very useful. But also the IX design can be improved with these settings. People are directed to what you want to show them on the map and cannot "get lost" or use the map for different purposes. So do not forget about what you want the user to see and use these map options! :)

## User Interface controls

While with Leaflet the **hash** was a separate plug-in, Mapbox provides these already. On the other hand, a basic map in Mapbox does not contain the controls by default as Leaflet does. So let's add these.
Mapbox offers some User Interface options. Look at https://docs.mapbox.com/mapbox-gl-js/api/#user%20interface 

:arrow_forward: Add navigation control to the map, showing zoom buttons:

```js
map.addControl(new mapboxgl.NavigationControl(), "top-left");
```

The `AttributionControl` gives options for showing and defining the small source reference at the bottom of the map. If no attribution is given in the map's style we can provide one ourselves. Also we can overrule the attribution control provided by the style. 

In the map options we set `{attributionControl: false}` and then we add a new attribution control:

```js
map.addControl(new mapboxgl.AttributionControl({
  compact:true,
  customAttribution: "hello there"
})
```
There is also a button for displaying a full screen map:

```js
map.addControl(new mapboxgl.FullscreenControl({container: document.querySelector('body')}));
```

####  WebGL support

Do you want a pop-up when someone opens you application and does not have WebGL support? Add the following code to your JavaSript file:

```js
    // Check for Mapbox gl support:
    if (!mapboxgl.supported()) {
        alert('Your browser does not support Mapbox GL');
    };
```

:arrow_forward: Use the MapboxGL API documentation te see what more you would like to add. 


:arrow_right: Continue to [[MapboxGL part 2]] start manipulation the map with JavaScript!