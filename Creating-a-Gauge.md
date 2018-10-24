
From the previous tutorial (Creating a Dashboard), we created a _new Dashboard instance_, referenced by the variable **Dashboard**.

The next step is to create a Gauge within the Dashboard. This can be done by calling the _addGauge()_ method on the dashboard instance:
```javascript
// addGauge( reference : String , configuration : Object );
var Gauge = Dashboard.addGauge("gauge-name",{
  class: "gauge-class",   // The CSS class to add to this gauge. A CSS class is useful for correct positioning of the gauge within the dashboard's container.
  width: "400px",       // Width of the gauge (any CSS-valid property will work)
  height: "400px"       // Height of the gauge (any CSS-valid property will work)
});
```

- The returned value from _addGauge()_ is the **Reference ID** of the gauge. In the example above, the reference is manually defined as _"gauge-name"_. 
- You can also write **null** as a reference and the constructor will automatically assign a 32-bit UUID instead.
- If another gauge with this same reference already exists in the dashboard, the method returns **false**
- The configuration object and its properties can individually be left undefined. By default the gauge will have 400x400px dimensions and no CSS classes attached. 

To define a gauge's CSS class it can be done in many ways depending on your implementation goals. A standard way is shown below.
```css
.gauge-class {
  position: absolute;
  left: 200px;
  top: 50px;
}
```
### Methods

**These methods apply directly to the DASHBOARD instance** 

| Method | Input | Result | Description |
|---------------|---------------|-------------|-----------|
| gaugeExists | id : String | Boolean | Check if a gauge exists in the dashboard |
| getGauge | id : String | Object | Get the direct reference to a gauge instance in the dashboard |
| addGauge | id : String , config : Object | String | Create a new gauge and add it to the dashboard |
| removeGauge | id : String | Boolean | Remove a gauge instance from the dashboard |

---

Alternatively, if you don't want to create an entire dashboard, but simply need one gauge, you can create it as a stand-alone object.
```javascript
var Gauge = new DashJS.gauge({
  target: "target-element",   // The target element where the gauge will be inserted (uses querySelector/JQuery syntax). You can also pass a direct reference from a selected element (e.g. $("element") OR document.querySelector("element")
  class: "gauge-class",       // The CSS class to add to this gauge. A CSS class is useful for correct positioning of the gauge within the dashboard's container.
  width: "400px",             // Width of the gauge (any CSS-valid property will work)
  height: "400px"             // Height of the gauge (any CSS-valid property will work)
});
```

### Methods

**These methods apply directly to the GAUGE instance** 

| Method | Input | Result | Description |
|---------------|---------------|-------------|-----------|
| defaultSettings | - | Object | Returns a configuration object with the default settings for a gauge |
| reset | - | Object | Remove the layers and elements in the gauge, but keep the gauge container |
| destroy | - | String | Remove the layers and elements in the gauge AND destroy the gauge container |
| build | - | Boolean | Build the scaffolding for the gauge (container, dimensions, classes) and add to DOM |
| export | - | Object | Export all data for this gauge in JSON format |
| import | data : Object | - | Import data to this gauge instance from JSON format |
 
### Continue to the next step: [Creating a Layer](https://github.com/evgenievdev/DashJS/wiki/Creating-a-Layer)
