# Navigation

[1. Create a Dashboard](https://github.com/evgenievdev/DashJS/wiki/Creating-a-Dashboard)

[2. Create a Cluster](https://github.com/evgenievdev/DashJS/wiki/Creating-a-Cluster)

[3. Create a Layer](https://github.com/evgenievdev/DashJS/wiki/Creating-a-Layer)

[5. Create an Element](https://github.com/evgenievdev/DashJS/wiki/Creating-an-Element)
  
[6. Writing a Custom Element](https://github.com/evgenievdev/DashJS/wiki/Writing-a-Custom-Element) - How to create your own extension for the library

# Initialization

If you are using the **production** version, simply load the compiled library in somewhere within your page's **head** or **body** tags
 
```html
<script type="text/javascript" src="path/to/dashjs.min.js"></script> 
```

If you are using the **developer** version, you must load all components (_in no particular order_).
 
```html
<script type="text/javascript" src="Core.js"></script> 
<script type="text/javascript" src="Schemas.js"></script> 
<script type="text/javascript" src="Verify.js"></script> 
<script type="text/javascript" src="Shapes.js"></script>
<script type="text/javascript" src="Elements.js"></script> 
```

### After loading the library, begin by **[Creating a Dashboard](https://github.com/evgenievdev/DashJS/wiki/Creating-a-Dashboard)**.
