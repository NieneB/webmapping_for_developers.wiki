In Leaflet step 4 we will add a GeoJSON file containing geo-spatial data to our map.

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

This is my GeoJSON polygon:


``` JSON
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {},
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [
              5.664052963256836,
              51.983241434598284
            ],
            [
              5.65272331237793,
              51.98186699036
            ],
            [
              5.64396858215332,
              51.97737332064479
            ],
            [
              5.657873153686523,
              51.96246168188569
            ],
            [
              5.688686370849609,
              51.9690720630921
            ],
            [
              5.683708190917969,
              51.97864216717502
            ],
            [
              5.673494338989258,
              51.98429867069855
            ],
            [
              5.664052963256836,
              51.983241434598284
            ]
          ]
        ]
      }
    }
  ]
}
```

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

### Adding a separate GeoJSON file to the map. 

We prepared a dataset for you that contains some sample points around Wageningen. But feel free to use any of your own data of your project.

:bangbang: If you use your own data:

* Make sure the data is saved as a geojson file
* in wgs84 coordinates
* Put the coordinate precision to 5, to keep your file to a reasonable size!

:arrow_forward: Test your geojson on [geojson.io](www.geojson.io) to see if you have a valid geojson file! 

:arrow_forward: Download the sample [dataset](https://raw.githubusercontent.com/NieneB/Webmapping_for_beginners/gh-pages/workshop/data/All_BFRO_Reports_points.geojson) or use your own file. 

:arrow_forward: Have a look at the file in your browser or text editor. Do you see how it is build up? It is a lot of notations! 

:arrow_forward: Right click: `Save Page As...`

:arrow_forward: Place the sample_points.geojson file ( or your own file ) in `yourDirectory` next to your html file! 

## Running a local server

When developing a website, a web designer needs to be able to see his webpages the same way the end user would. Sometimes simply clicking on and viewing your HTML files in the web browser is enough, but if you want to test dynamic content, you will need to set up a local web server. Doing this is quite simple and can easily be accomplished on Windows, Mac, and Linux. There are many types of web servers available, but we will be using the Python's SimpleHTTPServer as it is very easy to set up.

If we want to add a separate data file to our own map, we need to run a local server.

```
python -m SimpleHTTPServer [port]
```

If you do not know how to do this then follow the [[Running a local server]] first!


:bangbang: Make sure your server is running in `your working directory` ! Otherwise the code will not work. 

Is the server running? In the right place? Then we can add the code.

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

:arrow_right: Put your map online with the [[Hosting on Github]] tutorial!

:arrow_right: Continue to [[Introduction D3]]

