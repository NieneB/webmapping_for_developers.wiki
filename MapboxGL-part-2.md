Mapbox provides some basic styles. You can start using Mapbox services for free. But when hosting a lot of your data on their services or using their service for commercial goals Mapbox has a pricing plan.

Mapbox also offers the Mapbox Studio's style editor. A user interface where you can define your map style. Behind the scenes, Studio creates the style.json and hosts it on the Mapbox Styles API when published. This style is then accessible via endpoint to add to your map. If you are interested have a look at [Mapbox]()

In the next step we will learn how to use the Mapbox GL.js library without the Mapbox token! We will use alternative tile providers and learn how to manipulate the style with JavaScript at the client side. 

### Vector Tile Providers

* [Mapbox Studio](https://www.mapbox.com/mapbox-studio/)
* [Open Maptiles](https://openmaptiles.org/)
* [Maptiler](https://www.maptiler.com/)
* [ESRI](http://blogs.esri.nl/de-topografische-basiskaart-een-vertrouwd-beeld-met-nieuwe-technologie/)
* [PDOK Kadaster beta](https://github.com/PDOK/vectortiles-bgt-brt)
* [Gemeente Amsterdam beta](https://api.data.amsterdam.nl/api/) 
* [Webmapper Cartiqo beta](https://cartiqo.nl/)

### Making Vector Tiles

Making your own tiles is possible . You can find a list of all tile generators [here](https://github.com/mapbox/awesome-vector-tiles)

From experience we tried the following command line tools:

* Tippecanoe
* T-rex 
* Tegola

Online hosting: 

* Mapbox Studio
* Maptiler

Hosting 

* Geoserver
* tegola
* tileserver Mapzen Vector Tile Service

## Cartiqo

[Cartiqo](https://cartiqo.nl/) is a map developed by Webmapper. Cartiqo is a Vector Tile product based on open source geo data of the Netherlands. It provides a full and detailed map of the Netherlands customizable to your own likes. It is recently moved to [Maptiler](https://maptiler.nl/) for hosting. 

Have a look at the [documentation](https://github.com/webmapper/cartiqo-documentation)

For this workshop we can use the Vector Tiles of Cartiqo.


:arrow_forward: Use a Webmapper Cartiqo map to get rid of the Mapbox tokens:
 
```js
var map = new mapboxgl.Map({
    container: 'map',
    style: 'https://api.maptiler.com/maps/96f41b36-a033-4b38-9f22-e2f64fb3868e/style.json?key=BrAJoIaS66eahLFykljd',
    hash: true,
    zoom: 11,
    pitch: 60,
    bearing: 62.4,
    center: [ 4.8, 52.4]
});
```

## Manipulating the style with JavaScript

We can change the vector tile map on the client side with JavaScript. From mouse interaction to changing colors to dynamically updating text size etc.
But in order to do this we need to understand the style object a bit more. 

### The style

The map style itself is written as rules which define its visual appearance using the Mapbox GL Style Specification. It specifies:

* What data to draw: [Sources](#sources)
* What order to draw the data in: [Layers](#layers)
* How to style the data when drawing it: [Layers](#layers)
* Which fonts and icons to use: Glyphs & Fonts

This is the basics of a style:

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

The style definition is most commonly supplied in a `JSON` format. :link: Mapbox provides good documentation on the [style specifications](https://www.mapbox.com/mapbox-gl-js/style-spec/)

:arrow_forward: Have a look at the Topology style from Webmapper  https://ta.webmapper.nl/wm/styles/topography.json and the [Cartiqo Documentation](https://github.com/webmapper/cartiqo-documentation)

This is a complete styling JSON for a map made on the cartiqo source. Using all the source layers and types. 

![img](./img/layers_types_2.png)


#### Layers?!?! 

In Leaflet we call every data set or information source a **Layer**. We can have raster layers and vector layers. Even data layers, like geojson or image layers are possible. A **Layer** in Leaflet means adding some visible information from a specific source as a layer to the map. 

In MapboxGL we do not see the source data sets as layers! We define **Sources** and inside these sources we can have **source Layers**. A source layer is an individual layer of data within a vector source. A vector source can have multiple layers. 
Having a source and source layers does not mean it is visible on the map! Therefore we need a **Style Layer**. A style layer is used to add styling rules to a specific subset of data in a map style. Data from different sources can be mixed and matched in the client side by defining the style layer. (In MapboxGL there exists no **base layer** like in Leaflet) 

So when making a MapboxGL map we need a **Source** (which can be a vector tile source) and a **Style** defining which data needs to be rendered, when and how. Actually the **sources** are defined in the **map style**. 

### Get feature information in pop-up

It is very handy to see the attribute information of the feature on a mouse click. As a pop-up or in the console. This can help us to understand the style object a bit more but also can be used for user interaction.

:arrow_forward: Add the following code to your JavaScript to create a map click event. 

```js
    // Click event
    map.on('click', function (e) {
      new mapboxgl.Popup()
        .setLngLat(e.lngLat)
        .setHTML('You clicked at: ' + e.lngLat)
        .addTo(map);
    });

```
If we want to know what we clicked on we need to `query` the tile.

```js
// Click event
map.on('click', function (e) {
  let features = map.queryRenderedFeatures(e.lngLat.toArray());
  
  if (features.length > 0) {
    new mapboxgl.Popup()
      .setLngLat(e.lngLat)
      .setHTML(features[0].sourceLayer)
      .addTo(map);
  }
});
```


### Change a style layer

```js
map.on('load', function(){
    map.setPaintProperty('water', 'fill-color', '#ee00ff');
});
```

:arrow_forward: Use the style to change more layers and colors of the map. 





## Removing style layers

```js
   map.on('load', function () {
      if (map.getLayer('state-data')) map.removeLayer('state-data');
        map.removeLayer('labels')
      });
```


## Adding a style layer


```js
map.on('load', function(){
  map.addLayer({
    id: "newlayer",
    source: "wm_visdata",
    source-layer: ""
})
``` 

We can create style layers, accordingly on what data layers are available in the vector data. 

```js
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
            "type": "line",
            "source": "cartiqo",
            "source-layer": "boundaries",
            "maxzoom": 22,
            "minzoom": 0,
            "filter": ["==", "type", "province"],
            "paint": {
                "line-color": "#54D8CC",
                "line-width": 5
            }
        }
    ]
```

:information_source: The `"id"` is a custom name you give to the layer. You can give it any name you like.

:information_source: The `"source"` is the name of the source provided in the beginning of the style object. We called it `"cartiqo"`.

:information_source: The `"source-layer"` is the name of the data layer in the vector tiles. This information is fixed. We provided all the names of the layers for you already. A bit further on we will explain how you can request the vector tile information. 

:information_source: `"type"` is the rendering type of the layer. It can be one of `fill`, `line`, `symbol`, `circle`, `fill-extrusion`, `raster` or `background`. 

:information_source: `"paint"` Default paint properties for this layer.

There are more options you can give to a layer. For example:

 - filter
 - minzoom
 - maxzoom


## Interaction

The best part about developing your own map is we can add our own JavaScript interaction. This gives you a lot of freedom with the interactivity and the possibilities to extent your application with other libraries, like D3.js. Think about graphs, pop-ups, side panels, scroll stories. 

Let's start with adding a simple mouse move action! 

```js
 //Adding hover effect
map.on("mousemove", "admin", function(e) {
    panel.innerHTML = e.features[0].properties.name;
    map.setFilter("admin-hover", ["==", "name", e.features[0].properties.name]);
});

// Reset the state-fills-hover layer's filter when the mouse leaves the layer.
map.on("mouseleave", "admin", function() {
    map.setFilter("admin-hover", ["==", "name", ""]);
});
```

:arrow_forward: Add this code to your `main.js` JavaScript file.


We need an extra layer in the `style`. We make the layer with an empty filter. So it does not show up on the map on initialization. With the `mousemove` event we can change the filter so the layer is rendered.  

```json
 {
    "id": "admin-hover",
    "type": "fill",
    "source": "pdok",
    "source-layer": "admin",
    "maxzoom": 22,
    "minzoom": 0,
    "filter": ["==", "name", ""],
    "paint": {
        "fill-color" :"#3fa39a"
    }
},
```

:arrow_forward: Add this to the `style` object. 

When you refresh your browser the Admin layer will change color on your mouse movement! 


### Add source layers

We can add extra Sources and Layers to the map, after the style is loaded. 

```js

// On Load add GeoJSON SOURCE and LAYER
map.on('load', function (e) {
    // ADD GEOJSON SOURCE
    map.addSource('punten', {
        'type': 'geojson',
        'data': wurjson
    });
    // ADD an extra layer
    map.addLayer({
        'id': 'geojson-points',
        'type': 'circle',
        'source': 'punten',
        'layout': {},
        'paint': {
            'circle-color': '#000fff',
            'circle-radius': 10
        }
    });
});
```

:arrow_forward: Create a function `map.on('load, function(){})` in your `main.js` file to add the GeoJSON object.

:information_source: with `map.addSource` we add an extra source to the map. 

:information_source: `map.addLayer` adds an extra layer to the map, **on top off** the map. 

:link: Read about GeoJSON format [ here](http://geojson.org/)

:arrow_forward: Make your own GeoJSON [here](geojson.io)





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


Let's continue with [[MapboxGL part 3]] to build your own style json file from scratch.
