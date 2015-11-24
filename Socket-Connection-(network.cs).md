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

Once a connection is established, the Network Listener checks for available data from the client in the `Update()` method. etc. etc.

* read asynchronously
* why we don't use StreamReader.ReadLine()
* split on new line


  [`BeginAcceptTcpClient()`]: https://msdn.microsoft.com/en-us/library/system.net.sockets.tcplistener.beginaccepttcpclient(v=vs.110).aspx