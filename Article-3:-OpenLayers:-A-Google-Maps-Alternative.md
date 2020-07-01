# OpenLayers:  A Google Maps Alternative
![poster](https://i.imgur.com/lvDu8xW.jpg)

I made [an application](https://github.com/tnanhekhan/real-time-web-1920) that has a map of the city of Amsterdam. You can try it out right [here](https://live-tangle.herokuapp.com/). On this map you can claim parking spaces in real time. This application was the project for the real time web course of the Minor Web Development. The map was created with the [OpenLayers library](https://openlayers.org/). OpenLayers is a JavaScript library which renders a dynamic map on any web page. A lot like Google Maps, but open source and completely free.

## Table of Contents
- [Map](#map)
- [Web Map Services](#web-map-services)
- [Custom Layers](#custom-layers)
- [Pitfalls](#pitfalls)
- [Conclusion](#conclusion)
- [Sources](#sources)

## Setup
First you need to add the library to your project. This can be done by installing OpenLayers [npm package](https://www.npmjs.com/package/ol) or by including `<script src="https://cdn.jsdelivr.net/gh/openlayers/openlayers.github.io@master/en/v6.3.1/build/ol.js"></script>` at the bottom of your html just above the closing `</body>` tag. 

## Map
To get a visible map on your web page you need to add a map divider like `<div id="map" class="map"></div>` to your html. The map dimension properties are controlled through CSS, so you have to assign a width and height like for example:
```css
    .map {
      height: 400px;
      width: 100%;
    }
```

You can add this stylesheet `<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/openlayers/openlayers.github.io@master/en/v6.3.1/css/ol.css" type="text/css">` in the head of your html file for some basic styling.

If you've added everything correctly, then you shouldn't see anything. This is because we need to initialize the Map. You should probably create a script file and add this **below** where you added `<script src="https://cdn.jsdelivr.net/gh/openlayers/openlayers.github.io@master/en/v6.3.1/build/ol.js"></script>` or you could create a script tag and write javascript inline, it's up to you. Inside this file / script tag you add this:
```javascript
      const map = new ol.Map({
        target: 'map',
        layers: [
          new ol.layer.Tile({
            source: new ol.source.OSM()
          })
        ],
        view: new ol.View({
          center: ol.proj.fromLonLat([37.41, 8.82]),
          zoom: 4
        })
      });
```

You first initialize a new [OpenLayer Map](https://openlayers.org/en/latest/apidoc/module-ol_Map-Map.html) object. Within the `target` field of the object inside of the constructor of the Map object you add the id attribute of the html element you want the map to be. In the case of this example, the id will probably be `map`.

The second field of the object inside the Map constructor should be the `layers` field. This is an array which only has one entry for now, this entry will be a [Tile Layer](https://openlayers.org/en/latest/apidoc/module-ol_layer_Tile-TileLayer.html). These Tile layers are pre-rendered tiled images in grids. Like images of an map for example. In this case the Tile Layer will have need a [source](https://openlayers.org/en/latest/apidoc/module-ol_source_OSM-OSM.html) to fetch these tile images from. Our source will be [OpenStreetMap](https://www.openstreetmap.org/). You can add the OpenStreetMap source inside the `layers` array like this:
```javascript
        layers: [
          new ol.layer.Tile({
            source: new ol.source.OSM()
          })
        ]
```

The map will not display now because we are missing the view. The [view] represents the actual 2d view of the map. Stuff like zoom, map center and resolution are controlled by the view. The view contains the center of the map, which in this case are the coordinates `[37.41, 8.82]`. These coordinates center the map somewhere between Ethiopia and Kenya. This view has a zoom level of `4`, which is pretty zoomed out. If you've implemented everything correctly, your map should look a little something like this:

![map-setup](https://i.imgur.com/V7ft2Tv.png)

Great! We've set up our own OpenLayers map!

## Web Map Services
For my project i've used a [Web Map Service (WMS)](https://en.wikipedia.org/wiki/Web_Map_Service) of all available parking spaces within the city of amsterdam. This WMS is publicly available. The municipality of Amsterdam has [a lot of fun data](https://data.amsterdam.nl/datasets/zoek/) available developers can use for projects. I recommended taking a look at what is available and make something yourself.

What this WMS of parking spaces contains are a bunch of geometric shapes on a specific coordinates, like you can see in the Chrome dev tools below:
![wms-network](https://i.imgur.com/UlcCMiw.png) 

These Geometric shapes form the rough shape of the actual parking space on the map. I've added the WMS like a Tile Layer as explained above: 
```javascript
let wmsSource = new ol.layer.Tile({
    source: new ol.source.TileWMS({
        url: 'https://map.data.amsterdam.nl/maps/parkeervakken?service=WMS&request=GetMap&version=1.1.1',
        params: {"layers": "alle_parkeervakken"},
        crossOrigin: "anonymous"
    })
});
```
The only difference however is that the source is not another Map like OSM, because that would just draw over the existing map. The source is a [TileWMS](https://openlayers.org/en/latest/apidoc/module-ol_source_TileWMS-TileWMS.html). These are tiles which data comes from a WMS. These TileWMS accept parameters like what kind of layer you want to see, in this case the parameters are `{"layers": "alle_parkeervakken"}`. I've also put crossOrigin on `anonymous` otherwise we will have a lot of trouble with CORS.

You can add the `wmsSource` layer above to a map by just adding an extra entry to the layers array like: 
```javascript
    layers: [new ol.layer.Tile({source: new ol.source.OSM()}), wmsSource],
```
Now you are also able to see tiles on your map from a WMS. 

## Custom Layers
Other than a WMS we can also create a our own layer. In my project you can claim parking spaces by clicking on them and then claiming the parking space. After you've claimed a parking space, a little car icon will be shown in the map. As you can see in the example below:

![claim-gif](https://i.imgur.com/Vxmi6Zs.gif)

The way i've done this is by using [vectors](https://openlayers.org/en/latest/apidoc/module-ol_layer_Vector-VectorLayer.html). Vectors are used for client-side rendered data, perfect for my use case. So first I created an empty vector source and a vector layer:
```javascript
let claimedParkingSpaceVector = new ol.source.Vector()

let claimedParkingSpaceLayer = new ol.layer.Vector({
    source: claimedParkingSpaceVector
})
```
Then i've put a click listener on the map which gave me the Latitude and Longitude coordinates on wherever on the map is clicked:
```javascript
// Get Lat Long from click
map.on('click', (evt) => {
    const coords = ol.proj.toLonLat(evt.coordinate);
    const lat = coords[1];
    const lng = coords[0];

    parkingSpaceInfo.style.display = "none";
    history.replaceState(null, null, ' ');
    showParkingSpaceInfo(lat, lng, evt.coordinate);
});
```

Whenever you click a parking spot, the parking space info dialog is visible as can be seen in the gif above. Whenever you click on "claim" inside this dialog the LatLng is persisted to the database so it saves the claimed parking spaces. Client-side we are going to create a [feature](https://openlayers.org/en/latest/apidoc/module-ol_Feature-Feature.html) wherever the user clicked. A feature is a vector object with a geometry (coodinates).
```javascript
    const claimedParkingSpace = new ol.Feature({
        geometry: new ol.geom.Point(parkingSpace.coordinates),
        details: parkingSpace.details,
        name: parkingSpace.name
    });
```
A feature has a [point](https://openlayers.org/en/latest/apidoc/module-ol_geom_Point-Point.html) geometry attribute which contains the latitude and longitude of the parking space.

After creating the feature, the feature also will be styled by adding an [icon](https://openlayers.org/en/latest/apidoc/module-ol_style_Icon-Icon.html):
```javascript
    claimedParkingSpace.setStyle(new ol.style.Style({
        image: new ol.style.Icon(({
            crossOrigin: 'anonymous',
            src: '/img/car.png',
            scale: 0.5
        }))
    }));
```
The icon in this case is a static image of a blue car.

After we are done this feature is added to the vector layer we've created a while back:
```javascript
    claimedParkingSpaceVector.addFeature(claimedParkingSpace);
```

and don't forget to add the vector layer to the map!
```javascript
map.addLayer(claimedParkingSpaceLayer);
```

Now you are able to see your custom layer on your map.

## Pitfalls
Rendering the map takes a bit of horsepower however. So expect the performance of your website to take a hit:

![performance-lighthouse](https://i.imgur.com/w5AFdHb.png)

## Conclusion
The implementation of OpenLayers was quite fun to be honest. With my project i've also implemented sockets and a backing database for data persistence. So with sockets we have some real time goodness with the rendering of layers for the map and such. This project took a lot of trial and error however so don't be afraid to look at the official [OpenLayers](https://openlayers.org/en/latest/apidoc/index.html) documentation.

## Sources
https://openlayers.org/   
https://github.com/openlayers/openlayers  
https://data.amsterdam.nl/datasets/D6rMG5CdGBfp2Q/parkeervakken/   
  