### To create a dashboard, create a new instance of **DashJS.Dash()** 

```javascript
var Dash = new DashJS.Dash( Container );
```

**Container** - _string_ - the ID of the html element which will be used as a wrapper for the dashboard. Container may also be left _undefined_, the function will create a container div automatically and append it to **document.body**

**The function returns all the methods necessary to create _clusters_, _layers_ and _elements_**. They are as follows:


**Dash.New**
```javascript
.Cluster( Properties ) // i.e.: Dash.New.Cluster( Properties )
.Layer( ClusterReference , LayerName )
.Element( ClusterReference , LayerReference , ElementName , ElementType , Properties , ExportCustomMethods )
```
**Dash.Remove**
```javascript
.Cluster( ClusterReference )
.Layer( ClusterReference , LayerReference )
.Element( ClusterReference , LayerReference , ElementReference )
```
**Dash.Set**
```javascript
.Cluster( ClusterReference , ClassName )
.Element( ClusterReference , LayerReference , ElementReference , Property , NewValue )
```
**Dash.Export**
```javascript
.Cluster()
.Layer()
```

### After your new Dashboard instance has been created, continue by **[Creating a Cluster](https://github.com/evgenievdev/DashJS/wiki/Creating-a-Cluster)**