## Leaflet.js

Leaflet is an open-source JavaScript library for interactive web maps. It's lightweight, simple, and flexible, and is probably one of the most most popular open-source mapping library at the moment. Leaflet is developed by Vladimir Agafonkin (currently of MapBox) and other contributors. 

![Leaflet-logo](img/leaflet-logo.png)

Leaflet creates "Slippy" maps with raster tiled base layers, user interaction like panning and zooming, and feature layers that you supply. It handles various basic tasks like converting data to map layers and mouse interactions, and it's easy to extend with plug-ins. It will also work well across most types of devices. 

## Web maps

Web maps are made up of many small, square images called tiles. These tiles are typically 256x256 pixels and are placed side-by-side in order to create the illusion of a very large seamless image. A big advantage: all these little tiles load way faster than one big map! This kind of map is  called a "Slippy" map. 

![slippy map](http://maptime.io/anatomy-of-a-web-map/images/tiles-loading.gif)

Each zoom level has its own set of tiles. Zoom level 0 has 1 tile for the world. With each additional zoom level, the number of tiles increases exponentially. So zoom level 1 has 4 tiles for the world. Zoom level 2 has 16 tiles for the world ect. Learn more about the [google tiling scheme](https://www.maptiler.com/google-maps-coordinates-tile-bounds-projection/).

![Zoom levels](img/slippy_maps.jpeg)

As you can see, map tiles are static raster images on the web. These tiles need to live somewhere on the web page. They need to know when to load and they need to react when you click or drag. Leaflet is a JavaScript library that allows us to do just that.


## Workshop 

In [[Leaflet part 1]] we will set up the basics to show a standard background map with Leaflet.

In [[Leaflet part 2]] we will add custom markers, circles and polygons to our map.

In [[Leaflet part 3]] we will change the projection to RDNew(EPSG:28992) and add a WMS service from the CBS. 


## Setting up the basics

During the workshop we will work with a simple HTML page example. The examples can also be found in the git repository.  Feel free to set up a folder and structure for yourself or work in any framework you'd like. 

>For this workshop, we assume you already know HTML,CSS and some JavaScript. If not see the [Webmapping for Beginners](https://github.com/NieneB/webmapping_for_beginners_v2/wiki) workshop. This is almost the same workshop but includes more explanation about the basic concepts of HTML, CSS and JavaScript. 

:arrow_forward: Create a basic HTML document. 

``` html
<!DOCTYPE html>
  <html>
    <head>
      <title> My title </title>
    </head>
  <body>
    <H1>Example</H1>
    <script></script>
  </body>
</html>
```

## Setting up Leaflet.js

:arrow_forward: Go to http://leafletjs.com/download.html to use the latest hosted version of Leaflet.

``` html
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.5.1/dist/leaflet.css" />
<script src="https://unpkg.com/leaflet@1.5.1/dist/leaflet.js"></script>
```

:arrow_forward: Place the `leaflet.css Link` in the `<head>` of your html file.

:arrow_forward: Place the `leaflet.js script` library in the `<body>`. 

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

To initialize the map create a custom `<script>` tag in the HTML file and create a `L.map` instance. 

``` js
<script>
  //initialize the map         
  var map = L.map('map').setView([51.9741, 5.6688], 15);
</script>
```
By default (as we didn’t pass any options when creating the map instance), all mouse and touch interactions on the map are enabled, and it has zoom and attribution controls.

https://leafletjs.com/reference-1.5.0.html#map-example 

The map is fully customizable. Let's add a basemap first and then come back to this. 

As we do not see the map yet: We need a base layer. Or also called a basemap, reference map or tile provider. It consists of the multiple PNG images, so-called 'tiles'. We can create tiles ourselves and host them ourselves, but luckily there are a lot of tile providers out there! Free and on subscription. 


:arrow_forward: Create a `L.TileLayer` with the Openstreetmap provider. 

https://leafletjs.com/reference-1.5.0.html#tilelayer


:arrow_forward: Add the layer to the map. 

``` js
<script>
  //initialize the map         
  var map = L.map('map').setView([51.9741, 5.6688], 15);

  //Create baselayer - tiles         
  var backgroundMap = L.tileLayer('http://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}.png',{
    attribution: '<a href="http://openstreetmap.org">OpenStreetMap</a>contributors, <a href="http://creativecommons.org/licenses/by-sa/2.0/">CC-BY-SA</a>',
    maxZoom: 19
    }
  );
  
  backgroundMap.addTo(map);
</script>
```

:information_source: `var map =  L.map("map")` initializes the `map` variable and links it to our `<div id="map"></div>`. This will link the map content to the `<div>` content.

:information_source: `setView()` centres the map `([latitude, longitude], zoom level)`. The projection is Google Mercator. 

:information_source: Next we add our base-layer tiles. `L.tileLayer('http://...')` graps one from the internet. 

:information_source: `backgroundMap.addTo()` adds the tile layer to the map.


Now you have made your first web map!

:arrow_forward: Open your html file in your browser!

Do you see your map? Great! 


## Map options

Play around with your map to practice using different tiles, coordinates and zoom levels. For example make a map for a project you are currently working on.

Have a look at the Leaflet documentation: https://leafletjs.com/reference-1.5.0.html#map-example 

We can also write the options for the map like this:


```
let options = {
    zoom: 12, 
    center: [51.9741, 5.6688],
    maxZoom: 12,
    minZoom: 6,
    maxBounds:  [[40.712, -74.227],[40.774, -74.125]]
} 
let map = L.map('map', options );
```

:information_source: The `minZoom` and `maxZoom` restrict the map from zooming in or out further then those zoom levels. More about zoom levels see: https://wiki.openstreetmap.org/wiki/Zoom_levels

:information_source: The `maxBounds` are the coordinates of a bounding box to which the user is restricted. https://leafletjs.com/reference-1.5.0.html#latlngbounds

Finding easy creation of bounding boxes see: https://boundingbox.klokantech.com/

> ###  :bangbang: Tip!  
> Using these kind of map options, limits the use of the map to a great extent! When using a paid subscription plan on a tile provider this can be very useful. But also the IX design can be improved with these settings. People are directed to what you want to show them on the map and cannot "get lost" or use the map for different purposes. So do not forget about the map options. :)

:arrow_forward: Set the initial zoom level and center location of your map to the project area you are currently working on. 

:arrow_forward: Looking for a specific place to centre on? Find your coordinates here: [mapcoordinates.net](http://www.mapcoordinates.net/en)

### Different tiles

There are many different tile providers! Just copy their example code, replacing your own code starting from `L.tileLayer (... );` Have a look at this [Leaflet provider preview](https://leaflet-extras.github.io/leaflet-providers/preview/) application.

:arrow_forward: Try out some different styles in your map! 


### Plug-in Hash

Leaflet.js contains only the most basic task for making a web map. That why it is so light-weight and fast. Ideal for small maps on mobile applications with limited internet access. 

If you want to have more elaborate functionality in your map we will need to add plugins. 

A useful (and small) plugin for example is [Leaflet-hash](http://mlevans.com/leaflet-hash/) plugin. This plugin shows the position of your web map in the url of your web page. It gives the `z`: zoom level and the `x` and `y` coordinate. Now you can always return to the map where you last opened it, or share a specific location with someone else! 

:arrow_forward: Add this plug-in to your html file. 

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet-hash/0.2.1/leaflet-hash.js"></script>
```
:arrow_forward: In the custom code we will add the `hash` to our map. Put the code under the map variable: 

```js
// Hash in URL
var hash = new L.Hash(map);
```

That's it!

> ###  :bangbang: NOTE! 
> The inital `z/x/y` map position set in your code only works when initializing the map for the first time. Refreshing the browser with the `z/x/y` hash in the url will re-open the map at this last location, not the initial location you set in your code!
>
> If you want to go back to your original location set in your code, remove the `z/x/y` hash from the url to refresh the map. 



## Dealing with Map Events 

Every time something happens in Leaflet, e.g. user clicks on a marker or map zoom changes, the corresponding object sends an event which you can subscribe to with a function. It allows you to react to user interaction:

```js
function onMapClick(e) {
  alert("You clicked the map at " + e.latlng);
}

map.on('click', onMapClick);
```

Each object has its own set of events — see documentation for details. The first argument of the listener function is an event object — it contains useful information about the event that happened. For example, map click event object (e in the example above) has latlng property which is a location at which the click occured.

Let’s improve our example by using a popup instead of an alert:

```js

var popup = L.popup();

function onMapClick(e) {
  popup
    .setLatLng(e.latlng)
    .setContent("You clicked the map at " + e.latlng.toString())
    .openOn(map);
}

map.on('click', onMapClick);
```
Try clicking on the map and you will see the coordinates in a popup.

:arrow_right: Continue to [[Leaflet Step 2]]