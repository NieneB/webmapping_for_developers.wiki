In [[Leaflet step 2]] we will add markers, circles and polygons to our map.

### Vector Data vs Raster data
Our reference map consists of multiple tiles: static raster images. If you zoom or pan the map, new raster images are loaded into view. In this step, we will use native Leaflet JS functionality to draw markers, circles and polygons: vector objects. If you zoom or pan the map, these vector objects simply scale or move along. 

**Raster** data is like a picture that you would take with a digital camera: at the lowest level of abstraction, it is a list of pixels with values. When you ‘zoom in’ and look closer at raster data using an image viewer application, at some point you’ll see these discrete pixels, and it will look pixelated.

![raster](img/raster_data.png)

**Vector data** stores basic geometries rather than pixel data. No matter how much you ‘zoom in’ on vector data, you won’t see pixels: the data stored is composed of geometric points and lines, and only converted into an image when necessary.

![vector](img/vector_data.png)

Loading in vector data to your map is much more extensive then raster data. Because it contains all the data on coordinates and attributions, depending also on how elaborate your geo data is. A set of points is already much smaller in size then a set of highly detailed polygons. 
Therefore it is wise to only add a limited amount of vector data to your web map. Otherwise you will use too much loading time, making your map slow, or even the browser could die of too much data been tried to load in..  


### Pop-up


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

### Markers, circles and polygons
Now we will add some small amounts of custom markers, circles and polygons to your map. 

To add a marker to the map we use the `L.marker` instance. 

:url: https://leafletjs.com/reference-1.5.0.html#marker

:arrow_forward: Add the following to your Javascript:

``` js
var marker = L.marker([51.98514, 5.66647]).addTo(map);
```

https://leafletjs.com/reference-1.5.0.html#popup

:arrow_forward: Provide the markers with a pop-up. For the Forum we add the following pop-up:

``` js
var popup = "Write your pop up text here";
marker.bindPopup(popup); 
``` 


:arrow_forward: Now place a circle on the map, use your own coordinates:

``` js
var circle =  L.circle([51.98531, 5.66361], 500, {
  color: 'red',
  fillColor: '#f03',
  fillOpacity: 0.5
}).addTo(map);
``` 

:arrow_forward: Connect all previous markers with a polygon. Use all previous coordinates and combine them in the right order.

``` js 
var polygon = L.polygon(
  [[
    [51.98675, 5.66554], 
    [51.9875, 5.66832], 
    [51.98825, 5.66778], 
    [51.98779, 5.66602], 
    [51.98784, 5.66591], 
    [51.98758, 5.66501], 
    [51.98753, 5.66498], 
    [51.98675, 5.66554]
  ]]).addTo(map);
```


:arrow_forward: Have a look in your browser to see if you see all your markers and circles are on the map! If not, adjust the zoom and/or centre settings or change your coordinates! 


# Making a custom icon 

https://leafletjs.com/reference-1.5.0.html#icon

Instead of a simple circleMarker we can define our own markers! 
Leaflet has a `L.icon()` function for this.

:arrow_forward: Download the [big_foot_orange.png](https://raw.githubusercontent.com/NieneB/Webmapping_for_beginners/gh-pages/workshop/big_foot_orange.png) file and place it in `yourDirectory` next to the index.html file.

:arrow_forward: Replace the previous code for the marker and GeoJSON layer with the following code: 

```js
var bigfootIcon = L.icon({
  iconUrl: 'big_foot_orange.png',
  iconSize:     [15, 25], // size of the icon
});
``` 



### GeoJSON

[GeoJSON](http://geojson.org/) is the standard data type to create web maps with. You can add this data as another map layer.
The geodata that we want to add will be a GeoJSON file. JSON stands for JavaScript Object Notation. GeoJSON is a format for encoding a variety of geographic data structures. It’s also fairly human readable if you open it in a text editor. 

This is what  a point feature looks like:

``` JSON
{
  "type": "Feature",
  "geometry": {
    "type": "Point",
    "coordinates": [125.6, 10.1]
  },
  "properties": {
    "name": "Dinagat Islands"
  }
}
```

[geojson.io](http://geojson.io/#map=9/51.9036/4.9988) is a nice website where you can draw and validate a GeoJSON object. 

:arrow_forward: Go to [geojson.io](http://geojson.io/#map=9/51.9036/4.9988) and draw a simple(!) polygon in Wageningen. Make it simple because every click is a set of extra coorinates and we don't want our data to become too big! 



:information_source: The GeoJSON file starts with defining its `type` and `features`. The `type` is a FeatureCollection, meaning it can contain multiple geometries of type, point, line and polygons combined. 

:information_source: All the geometries are in the `features` array. The array starts with a square bracket `[` and closes with `]`. Here we only have one polygon in our features array. 

:information_source: Per feature, there is a `type`, `properties` and the `geometry`. In the `properties` you are free to define your own attributes like a name, type, function ar any kind of data you have about the feature. 

GeoJSON supports the following geometry types: `Point, LineString, Polygon, MultiPoint, MultiLineString, and MultiPolygon`. Geometric objects with additional properties are Feature objects. Sets of features are contained by FeatureCollection objects.

It uses the World Geodetic System 1984, and units of decimal degrees.

The GeoJSON format specification can be found [here](http://geojson.org/) and [here](https://tools.ietf.org/html/rfc7946).

## Adding a simple GeoJSON to the map

Let's add this simple feature to our map. We can just put it in our code. 

:arrow_forward: Copy your GeoJSON object in your code, above the map definition! Make sure to declare it a variable by giving it a name:

````js
var myGeojson = {
 "type": "FeatureCollection",
  "features": [
    // ... 
  ]
}
````

:arrow_forward: Add the GeoJSON layer to your map. Place this after the map definition.

````js
// ADD the geoJSON Layer
L.geoJSON(myGeojson).addTo(map);
````

So what if you have your own dataset, containing many features? It is going to look like a mess if we want to add that inline in the code.. In the next step we will learn how to add a separate file with data to our map. 

## Adding a GeoJSON layer to Leaflet.

First we will define the style for our geojson markers in our code. The sample data exists out of points which we will style as circles. If you have another kind of geometry, check the [Leaflet documentation](https://leafletjs.com/reference-1.5.0.html#geojson) on how the add your style.


This bit of code, defines a circle marker style for our points that we add later.

:arrow_forward: Copy the code between your `<script>` tags and after your previous code.

``` js
// Create a marker style
var geojsonMarkerOptions = {
  radius: 8,
  fillColor: "#ff7800",
  color: "#000",
  weight: 1,
  opacity: 1,
  fillOpacity: 0.8
};
```

This creates a object `geojsonMarkerOptions` with the properties that define the marker style. The circle will be 8 pixels in radius and orange of color. 

GeoJSON objects are added to the map through a GeoJSON layer. To create it and add it to a map, we use the following code:

``` js
L.geoJSON(geojsonFeature, properties).addTo(map);
```

Alternatively, we could create an empty GeoJSON layer and assign it to a variable so that we can add more features to it later.

``` js
var myLayer = L.geoJSON().addTo(map);
myLayer.addData(geojsonFeature);
```

In our example we create a empty geoJSON layer but do define some properties for it already! 

:arrow_forward: Create an empty geojson layer by adding the following code: 

``` js
//create a empty geojson layer
var geojson = L.geoJson(null,{
  pointToLayer: function (feature, latlng) {
    return L.circleMarker(latlng, geojsonMarkerOptions);
  }
}).addTo(map);
```


The `pointToLayer` is a function defining how GeoJSON points spawn Leaflet layers. It is internally called when data is added, passing the GeoJSON point feature and its LatLng. The default is to spawn a default Marker: 

``` js
function(geoJsonPoint, latlng) {
  return L.marker(latlng);
}
```

Instead of the default, we spawn a L.circleMarker here with our predefined options that are stored in the `geojsonMarkerOptions` object.

Now it is time to add the real data to our GeoJSON object, because there is nothing to see yet!


## Get GeoJSON data with XMLHttpRequest 

We need to get our data to our website. 

:arrow_forward: Copy the following code between your `<script>` tags and after your previous code.

```js
// new Http Request
var xhttp = new XMLHttpRequest();

// set the request method and data file
xhttp.open('GET', encodeURI("/sample_points.geojson"));

//specify what must be done with the geojson data to the layer when request is successfully
xhttp.onload = function() {
  if (xhttp.readyState === 4) {
      // add the json data to the geojson layer we created before!
      geojson.addData(JSON.parse(xhttp.responseText));
    } else {
      alert('Request failed.  Returned status of ' + xhttp.status);
    }
};

// send the request
xhttp.send();
```

> ### XMLHttpRequest
> XMLHttpRequest (XHR) is an API in the form of an object whose methods transfer data between a web browser and a web server. The object is provided by the browser's JavaScript environment. 
> All modern browsers have a built-in XMLHttpRequest object to request data from a server. The XMLHttpRequest object is a developers dream, because you can:
>
>    Update a web page without reloading the page
>    Request data from a server - after the page has loaded
>    Receive data from a server  - after the page has loaded
>    Send data to a server - in the background


The first line in the example above creates an new XMLHttpRequest object:

```js
var xhttp = new XMLHttpRequest();
```

The second line sets a open method which uses the `GET` method on the url on our own local server. 

```js
xhttp.open('GET', encodeURI("/sample_points.geojson"));
```

The third part sets what will be invoked on the onreadystatechange. readyState 4 means the HTTP response content has finished loading, the readyState property of the XMLHttpRequest object should be assigned a value of 4 (DONE). Now we can do something with the response! the responseText, is our geoJSON data set! So the geoJSON text from our file is parsed to our geojson layer which we created before!

```js
xhttp.onload = function() {
  if (xhttp.readyState === 4) { 
    geojson.addData(JSON.parse(xhttp.responseText));
  }
  ...
}; 
```

If the readyState is not done, the `else` statement will alert a warning with the xhttp.readyState it is in. 

```js
else {
  alert('Request failed.  Returned status of ' + xhttp.readyState);
}
```

Eventually we will have to send the request.

```js
xhttp.send();
```

So let's have a look if it worked:

:arrow_forward: Refresh your localhost:8000/index.html page. Do you see your data?


## Data driven styling

In order to make our style dependent on the data we have to create a style `function` instead of an `object`. 

In this code the circle marker radius will depend on the id number! 

```js
 // Create a marker function
function geojsonMarkerOptions(feature) {
    return {
    radius: feature.properties.id,
    fillColor: "#ff7800",
    color: "#000",
    weight: 1,
    opacity: 1,
    fillOpacity: 0.8
    }
};

//create a empty geojson layer
var geojson = L.geoJson(null, {
    pointToLayer: function (feature, latlng) {
        return L.circleMarker(latlng, geojsonMarkerOptions(feature));
    }
}).addTo(map);
```



```js
var bigfootIcon = L.icon({
  iconUrl: 'big_foot_orange.png',
  iconSize:     [15, 25], // size of the icon
});

//create the geojson layer
var geojson = L.geoJson(null,{
  pointToLayer: function (geoJsonPoint, latlng) {
  return L.marker(latlng, {icon: bigfootIcon});
  }
  }).addTo(map);
```

First we define an icon with `L.icon()`. We have given the object a couple of options. Many options are available, but we just need two for now. The URL is the path to the image file, in this case the big_foot_orange.png file.  It is in the same directory as the HTML page.

See the [marker docs](http://leafletjs.com/reference-1.1.0.html#marker) and the [icon docs](http://leafletjs.com/reference-1.1.0.html#icon) for all the possibilities!

Then the GeoJSON layer gets an L.marker instead of a L.circleMarker and the icon is passed in this.

:arrow_forward: Find yourself another nice marker to pass to your map. It can be a .png file but also .gif files are possible! 
