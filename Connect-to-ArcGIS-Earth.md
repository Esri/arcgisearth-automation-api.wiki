## Connect to ArcGIS Earth

To work with Automation API, you need a specific endpoint address for sending requests. The endpoint address for ArcGIS Earth Automation API is defined as net.tcp//localhost/arcgisearth.

1. Add ArcGIS Earth Automation API contract file to your program. The contract file contains definitions of APIs, exceptions, and callback functions.

2. Add the following references to your program.
`System.Drawing
System.Runtime.Serialization
System.ServiceModel`

3. Call to connect with ArcGIS Earth as shown in the following code:
`// Create binding
int MaxBuffer = 2147483647;
NetNamedPipeBinding binding = new NetNamedPipeBinding(NetNamedPipeSecurityMode.None);
binding.MaxBufferPoolSize = MaxBuffer;
binding.MaxBufferSize = MaxBuffer;
binding.MaxReceivedMessageSize = MaxBuffer;

// Create endpoint
// Note, the address is "net.tcp//localhost/arcgisearth" by default
string address = "net.tcp//localhost/arcgisearth";
ServiceEndpoint se = new ServiceEndpoint(
	ContractDescription.GetContract(typeof(IEarthNamedpipeService)),
    binding,
    new EndpointAddress(address));

_factory = new DuplexChannelFactory<IEarthNamedpipeService>(new InstanceContext(this), se);
IEarthNamedpipeService channel = _factory.CreateChannel();

// Get JSON description
string cameraJson = channel.GetCameraJson();`