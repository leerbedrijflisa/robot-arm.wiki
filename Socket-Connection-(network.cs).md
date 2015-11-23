# File use
######This file cares for the connection between the player(Unity) and the client.
______
Here a quick chronologic overview.
### Void Start
At the start of the program we want a connection that persists until the user decides to stop.
### Void Update
While having that connection we want to check for incomming messages.
### ReceiveMessage()
This function is called in the **update void**. It scans the message and filters out certain  keypresses that we want to give a specific function to. So basically this function filters the message and gives the converted message back.
### OnAcceptTcpClient()
This function is called in the **start void**. It is a _Asynchronous_ function that basically waits for a connection without haveing to pause the player(Unity).
______
Here a deeper explanation in chronological order.
## Start()
####Contains:

`Application.runInBackground ` Keeps the player(Unity) running when it is running in the background.
###### Makes a socket and a listener
`line 1-2`	Makes the socket(IP, port).		
`line 4`	Makes a TcpListner that listens for connections from TCP network clients.	

	1 |		int port = 9876;
	2 |		IPAddress localhost = IPAddress.Parse("127.0.0.1");
 	3 |		// Makes a listener
	4 |		_server = new TcpListener(localhost, port);
###### Begin listening Asynchronously
`_server.BeginAcceptTcpClient(new AsyncCallback(OnAcceptTcpClient), _server);`	
Starts listening and begins an _Asynchronous_ operation to accept an incoming connection attempt.	
	
#### Explanation _Asynchronous_
In computer programs, asynchronous operation means that a process operates independently of other processes, whereas synchronous operation means that the process runs only as a result of some other process being completed or handing off operation. A typical activity that might use a synchronous protocol would be a transmission of files from one point to another. As each transmission is received, a response is returned indicating success or the need to resend. Each successive transmission of data requires a response to the previous transmission before a new one can be initiated.

# Update()
####Contains:
`if statement` with condition: `(_client != null && _client.Available > 0)`:	
This if statement checks every frame(because of the `update()`) if the `_client` is full and is available.	
`string message = ReceiveMessage();`:
Will call the function `ReceiveMessage()` that will then filter the message and return a string(a deeper understanding of `ReceiveMessage()` is provided further in this wiki).	
The next `if statement` checks if the message containts something, and sends a message to the player what message has been received.


