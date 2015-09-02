Methods member of class 'ServerMethod'<br/>
<br/>

| Method | Input | Return |
|:-------|:------|:-------|
|InitializeServer();  | **int** port, **int** limit <br/> **string** password, **bool** usePassword <br/> **bool** useNAT  | No return value |

**InitializeServer**<br/><br/>
`public static void InitializeServer(int port, int limit, string password, bool usePassword, bool useNAT)`<br/><br/>

Initializes the server using builtin Network.InitializeServer. Uses the string **password** as the server's incoming password if bool **usePassword** returns true. **limit** defines the maximum allowed connections to the server. Server will bind to the networking port specific by **port**. Network Address Translation (NAT) will be used if **useNAT** returns true. Strongly recommended to set **useNAT** as !Network.HavePublicAddress();.