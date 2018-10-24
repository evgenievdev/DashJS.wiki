### To create a dashboard, create a new instance of **DashJS.dash()** 

```javascript
var Dashboard = new DashJS.dash({
  target: "#target-element"     // The target parameter can be a String or an Object referring to a element query result (e.g. document.querySelector("#target-element) OR $("#target-element"))
});
```

The target element where the dashboard will be placed should ideally have a CSS class attached to it which has defined the dimensions of the container and allows it to serve as a parent with a relative position when placing gauges inside it.

```css
.Dashboard {	
  width:1200px;
  height:400px;
  position:relative;
}
```

The dashboard container will then look something like this:
```html
<div id="target-element" class="Dashboard">
<!-- Dashboard data will be inserted here -->
</div>
```

### After your new Dashboard instance has been created, continue by **[Creating a Gauge](https://github.com/evgenievdev/DashJS/wiki/Creating-a-Gauge)**