## Start()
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
### Description
`line 11`    Keeps the player(Unity) on when it is running in the background.