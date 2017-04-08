
From the previous tutorial (Creating a Dashboard), we created a _new Dashboard instance_, referenced by the variable **Dash**.

The varible we created now becomes the reference point for anything related to this particular dashboard. 

The first thing to do after creating a **Dashboard** is to create a **Cluster** within that dashboard. 

**Clusters** are rectangular blocks placed somewhere within the Dashboard, where Elements (such as bars, labels, needles, etc.) can be created (within Layers).

**Creating a **Cluster** can be done using the following code:**

```javascript
var Properties = {
   Name: 'Cluster_Reference_Name',
   CSS_Class: 'Your_CSS_Class_Name'
};

var Cluster = Dash.New.Cluster( Properties );
```

**Name** - _string_ - the name used to reference this Cluster. If the name specified clashes with an already existing Cluster, **the function will exit prematurely and return false**.

Alternatively you can leave this field empty or undefined, a numeric reference will be generated automatically. 


**CSS_Class** - _string_ - The name of the CSS Class which will be applied to the container (div - automatically created) for this cluster. Within this class, you must specify **width** and **height** values, which will be used for rendering and positioning of the cluster within the dashboard container.

**Example of CSS Class: **

```css
.Your_CSS_Class_Name {
   width: 400px;
   height: 400px;
   position:relative;
   float:left;
   top: 0px;	
}
```

**If you have done everything correctly, the function will return the reference (name) for this newly created Cluster**

### You can then continue with [Creating a Layer](https://github.com/evgenievdev/DashJS/wiki/Creating-a-Layer)
