Connecting to Robot Arm
===========================

External applications can connect to Robot Arm using a socket connection. Robot Arm runs as a server on localhost and listens on port 9876 for incoming TCP connections.

Using the Network Listener
--------------------------

`Network.cs` describes a component that listens for incoming connections. You can add the component to any object in the scene, but for clarity it's probably best to create an empty object and call it something like Network Listener.

Make sure you only have one object with the Network Listener component attached to it, otherwise the script will fail.

How the Network Listener works
------------------------------

The first task of the Network Listener is to wait for incoming connections. It sets up this process in the `Start()` method by calling [`BeginAcceptTcpClient()`](). This waits for the incoming connections asynchronously, otherwise Robot Arm will hang until someone connects to it.

Once a connection is established, the Network Listener checks for available data from the client in the `Update()` method.

How it handles messages from the client
---------------------------------------

We receive data in the `Update()` method. The if statement waits till the client had send some data(in bytes). Subsequently after conferming that the client had send some data, `FilterDataIntoMessage()` method will take care of filtering out the `enter keypresses`. If there is an`enter keypress`(10 or 13, dependents on the OS) found, the message will be 'cut-off' and send back(the filtering is done), so the message can be shown.

#### The reason why we *don't* use `StreamReader.ReadLine()`

The reason why we use `FilterDataIntoMessage()` method instead of `ReadLine()` is simple because _we_ want to decide when the message gets send not every keypress like `Readline()` does.		
With `ReadLine()` takes every keypress as a message.	
With `FilterDataIntoMessage` method we decide to end the message when it finds a `Enter`.	



* read asynchronously
* why we don't use StreamReader.ReadLine()
* split on new line