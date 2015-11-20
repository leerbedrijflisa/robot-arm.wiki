# Start()
Start is called exactly once in the lifetime of the script and is called before the Update.   

	9 |	void Start()
	10|	{
	11|		Application.runInBackground = true;
	12| 	
	13|		int port = 9876;
	14|		IPAddress localhost = IPAddress.Parse("127.0.0.1");
	15|		_server = new TcpListener(localhost, port);
	16|		_server.Start();
	17|		_server.BeginAcceptTcpClient(new AsyncCallback(OnAcceptTcpClient), _server);
	18|	}
### Explanation void Start()
`line 11`	Keeps the player(Unity) running when it is running in the background.	
`line 13-14`	Makes the socket(IP, port).		
`line 15`	Makes a TcpListner that listens for connections from TCP network clients.	
`line 16-17`	Starts listening and begins an asynchronous operation to accept an incoming connection attempt.	
### Explanation _Asynchronous_
In computer programs, asynchronous operation means that a process operates independently of other processes, whereas synchronous operation means that the process runs only as a result of some other process being completed or handing off operation. A typical activity that might use a synchronous protocol would be a transmission of files from one point to another. As each transmission is received, a response is returned indicating success or the need to resend. Each successive transmission of data requires a response to the previous transmission before a new one can be initiated.

# Update()
Update is called every frame, if the MonoBehaviour is enabled.   

	20|	void Update()
	21|	{
	22|	    if (_client != null && _client.Available > 0)
	23|	    {
	24|	        string message = ReceiveMessage();
	25|	        if (message != "")
	26|	        {
	27|	          Debug.Log(string.Format("Message received:\n{0}", message));
	28|	        }
	29|	    }
	30|	}
### Explanation void Update()
`if statement 22-29` Checks if the client is defined and has data that has been received from the network and is available to be read.	
`line 24` Goes through the function `ReceiveMessage()` that takes care of the message (deeper explanation further in this wiki).	
`if statement 25-28` Checks if there is a message to show and sends it to Unity's console.
### Explanation function ReceiveMessage()
`	private string ReceiveMessage()
	{
Debug.Assert(_client != null, "The client is empty.");
Debug.Assert(_client.Available > 0, "The client is not available.");
		
NetworkStream stream = null;
		
stream = _client.GetStream();
			
while (stream.DataAvailable) 
{
int i = stream.ReadByte();
if (i == 10)
{
string msg = message.ToString();
message = new StringBuilder();
return msg.ToString();
}
else if (i == 13) { }
 else
{
message.Append((char) i);
}
}
return String.Empty;
}
`