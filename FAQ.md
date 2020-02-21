
**What is the solution.js API?**

The solution.js is an API developed to help create and deploy solution items into ArcGIS Online Organizations. 


**What is a Solution Item?**

A Solution Item defines a series of mapping applications, maps, and layers which work together to address business needs or solve a problem. 


**What do I need to author a Solution Template?**

To create a solution template, an app must be shared to a group. All maps and layers will be discovered by the API. The group must also have the tag: deploy.solution. 

If the solution being authored will have updates and the map and layers will be reused, a unique tag must be added as well. This tag will need a globalid for each solution template and have the prefix: deploy.commonid. 

Example: deploy.commonid.8b53b50a-c541-49f2-98c9-92dc7ce6d1029


**What do I need to deploy a Solution Item?**

To deploy a solution, the ArcGIS Online account being used must be able to publish and host data (all serexcept Viewer).


**What do I get with a deployed Solution Item?**

When deploying a solution item, you will get everything the included applications will require. This includes all maps, layer schemas, and layer views. 
