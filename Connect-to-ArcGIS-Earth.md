To work with Automation API, you need a specific endpoint address for sending requests. The endpoint address for ArcGIS Earth Automation API is defined as `net.tcp//localhost/arcgisearth`.

1. Add [ArcGIS Earth Automation API contract file](https://github.com/ArcGIS/arcgisearth-automation-api/blob/master/EarthAPITestClient/EarthAPIUtils/IEarthNamedpipeService.cs) to your program. The contract file contains definitions of APIs, exceptions, and callback functions.

2. Add references to your program.

       System.Drawing
       System.Runtime.Serialization
       System.ServiceModel


3. Call to [connect](https://github.com/ArcGIS/arcgisearth-automation-api/blob/master/EarthAPITestClient/EarthAPIUtils/EarthNamedpipeAPIUtils.cs#L239) to ArcGIS Earth.


For more details please refer to [sample](https://github.com/ArcGIS/arcgisearth-automation-api/tree/master/EarthAPITestClient).