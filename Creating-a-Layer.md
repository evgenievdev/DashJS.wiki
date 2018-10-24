---
The library provides a simple layering system for each gauge. Each layer can hold an unrestricted amount of **elements** in it. The purpose behind the system is to help with performance optimization and content separation. In simple terms, each layer within the gauge is an _SVG element_ which spans across the entire gauge container. Every new layer added is stacked on top of the previous ones. 

Every gauge has a **"base"** layer which exists by default upon instancing. You can add as many layers as you wish, but you are not obligated to do so - one layer per gauge is enough for most applications.

Continuing from the previous tutorial, if you are using the Dashboard approach, to add a layer to a gauge you simply call:
```javascript
Dashboard.addLayer("existing-gauge-id" , "new-layer-id");
```

- If the gauge id you specify is not a valid one (i.e. your dashboard doesn't have any gauges with that reference), **false** is returned
- If the layer id you specify already exists for this gauge, **false** is returned
- If you leave the layer id parameter undefined, a 32-bit UUID will automatically be generated for the layer.
- If the method is successful, the ID of the layer is returned

---
If you are using the stand-alone gauge, instead you call:
```javascript
Gauge.addLayer("new-layer-id");
``` 
- The same principles as above apply to this method, except here a gauge reference id is not needed.
 