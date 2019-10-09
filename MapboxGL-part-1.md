# MapboxGL.js

Mapbox GL JS is a JavaScript library that uses WebGL to render interactive maps from vector tiles and Mapbox styles.

Different from Leaflet, we now need our Vector Tiles **AND** a map style. The vector tiles come without styling. 

## Layers?!?! 

In Leaflet we call every data set or information source a **Layer**. We can have raster layers and vector layers. Even data layers, like geojson or image layers are possible. A **Layer** in Leaflet means adding some visible information from a specific source as a layer to the map. 

In MapboxGL we do not see the source data sets as layers! We define **Sources** and inside these sources we can have **source Layers**. A source layer is an individual layer of data within a vector source. A vector source can have multiple layers. 
Having a source and source layers does not mean it is visible on the map! Therefore we need a **Style Layer**. A style layer is used to add styling rules to a specific subset of data in a map style. Data from different sources can be mixed and matched in the client side by defining the style layer. (In MapboxGL there exists no **base layer** like in Leaflet) 

So when making a MapboxGL map we need a **Source** (which can be a vector tile source) and a **Style** defining which data needs to be rendered, when and how. Actually the **sources** are defined in the **map style**. 

A **Mapbox style** contains all the elements we need for a map:

- The source like the Vector Tiles
- Styling information per **style layer**
- Fonts, Sprites and Glyphs

![](img/tiles_styles_sprites_glyphs.png)


## What are Vector Tiles

https://docs.mapbox.com/help/glossary/vector-tiles/

Vector tiles are a way to deliver geographic data in small chunks to a browser or other client app. Vector tiles are similar to raster tiles but instead of raster images the data returned is a vector representation of the features in the tile. 

Vector tiles make huge maps fast while offering full design flexibility. They are the vector data equivalent of image tiles for web mapping, applying the strengths of tiling – developed for caching, scaling and serving map imagery rapidly – to vector data.


Vector tiles have two important advantages over fully rendered image tiles:

* Styling - as vectors, tiles can be styled when requested, allowing for many map styles on global data
* Size - vector tiles are really small, enabling global high resolution maps, fast map loads, and efficient caching

As the name suggests, vector tiles contain vector data instead of the rendered image. They contain geometries and metadata – like road names, place names, house numbers – in a compact, structured format. Vector tiles are rendered only when requested by a client, like a web browser or a mobile app. Rendering happens either in the client (Mapbox GL JS, Mapbox iOS SDK, Mapbox Android SDK) or on the fly on the server (map API). 

#### We will work with the Protocol buffers (Mapbox) standards 

Mapbox have defined an open standard for vector map tiles called "vector-tile-spec" which uses Google protocol buffers for space-efficient data serialisation. Web Mercator is the projection of reference, but vector tiles may be used to represent data with any projection and tile extent scheme. It is also tied to the Mapnik rendering engine, using a "serialized version of the internal data that Mapnik uses".

More about mapbox vector tile: https://www.mapbox.com/vector-tiles/specification/


## Workshop 


## Setting up the basics

During the workshop we will work with a simple HTML page example. The examples can also be found in the git repository. Feel free to set up a folder and structure for yourself or work in any framework you'd like. 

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


:arrow_forward: Go to https://www.mapbox.com/mapbox-gl-js/api/.

``` html
<script src='https://api.tiles.mapbox.com/mapbox-gl-js/v0.45.0/mapbox-gl.js'></script>
<link href='https://api.tiles.mapbox.com/mapbox-gl-js/v0.45.0/mapbox-gl.css' rel='stylesheet' />
```


## Creating our first map

https://docs.mapbox.com/mapbox-gl-js/api/#map

```js
mapboxgl.accessToken = '<YourAccess token>';

var map = new mapboxgl.Map({
    container: 'map',
    style: 'mapbox://styles/mapbox/streets-v9',
    hash: true,
    zoom: 11,
    pitch: 60,
    bearing: 62.4,
    center: [ 4.8, 52.4]
});
```


:arrow_forward: Copy this code into your `main.js` file and save it. 

:arrow_forward: Use your own Mapbox Access token. You can find this when you log in to your own Mapbox account. 

:information_source: `new mapboxgl.Map({...});` creates a mapbox GL map! 

:information_source: `container: "map"` places the map in our `<div id="map">` object from the HTML file. 

:information_source: `style: 'mapbox://styles/mapbox/streets-v9'` is the mapbox url for the tiles, style, fonts and Glyphs! . 


A default Mapbox style contains all the elements we need for a map:

- Vector Tiles
- Styling information
- Fonts, Sprites and Glyphs

![](img/tiles_styles_sprites_glyphs.png)



:information_source: `hash: true` puts the #location in the URL of our map. With `/zoom/lat/long/angle`. See what happens to the URL of your map when you pan around. 

:information_source: `zoom`,`pitch` , `bearing` and `center` set the starting position of our map when opening it the first time. Now pointing to Amsterdam. 
