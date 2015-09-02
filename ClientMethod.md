Methods member of class 'ClientMethod'<br/><br/>

| Method | Input | Return |
|:-------|:------|:-------|
|ConnectToServer();  | **string** ipAddress, **int** port <br/> **string** password, **bool** usePassword | No return value |

ConnectToServer<br/><br/>

`public static void ConnectToServer(string ipAddress, int port, string password, bool usePassword)`<br/><br/>

Connections to the specific address **ipAddress** through port **port**. If **usePassword** returns true, the password **password** will be used when connection to the server.