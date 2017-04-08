To create a dashboard, create a new instance of **DashJS.Dash()** 

```javascript
var Dash = new DashJS.Dash( Container );
```

**Container** - _string_ - the ID of the html element which will be used as a wrapper for the dashboard. Container may also be left _undefined_, the function will create a container div automatically and append it to **document.body**

**The function returns all the methods necessary to create _clusters_, _layers_ and _elements_**. They are as follows:


**Dash.New**

    .Cluster( Properties )
    .Layer( ClusterReference , LayerName )
    .Element( ClusterReference , LayerReference , ElementName , ElementType , Properties , ExportCustomMethods )

**Dash.Remove**

    .Cluster( ClusterReference )
    .Layer( ClusterReference , LayerReference )
    .Element( ClusterReference , LayerReference , ElementReference )

**Dash.Set**

    .Cluster( ClusterReference , ClassName )
    .Element( ClusterReference , LayerReference , ElementReference , Property , NewValue )

**Dash.Export**

    .Cluster()
    .Layer()