## Interactivity on the map events


## Manipulating the style with JavaScript

We can change the vector tile map on the client side. In order to do this we need to understand the style object a bit more. 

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

:arrow_forward: Have a look at the Topology style from Webmapper  https://ta.webmapper.nl/wm/styles/topography.json 


This is a complete styling JSON for a map made on the cartiqo source. Using all the source layers and types. 

![img](./img/layers_types_2.png)


#### Layers?!?! 

In Leaflet we call every data set or information source a **Layer**. We can have raster layers and vector layers. Even data layers, like geojson or image layers are possible. A **Layer** in Leaflet means adding some visible information from a specific source as a layer to the map. 

In MapboxGL we do not see the source data sets as layers! We define **Sources** and inside these sources we can have **source Layers**. A source layer is an individual layer of data within a vector source. A vector source can have multiple layers. 
Having a source and source layers does not mean it is visible on the map! Therefore we need a **Style Layer**. A style layer is used to add styling rules to a specific subset of data in a map style. Data from different sources can be mixed and matched in the client side by defining the style layer. (In MapboxGL there exists no **base layer** like in Leaflet) 

So when making a MapboxGL map we need a **Source** (which can be a vector tile source) and a **Style** defining which data needs to be rendered, when and how. Actually the **sources** are defined in the **map style**. 


### Get feature information in pop-up

We can also see attribute information about a feature on a mouse click. 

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


Let's continue with [[MapboxGL part 2]] to add map events and user interaction. 
