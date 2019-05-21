Welcome to the EasyTcp wiki!
First download the [nuget package](https://www.nuget.org/packages/EasyTcp/).

# Getting started
Use the namespace "EasyTcp" for the Message and Encryption class. The Message class is used by the event handler DataReceived. The Encryption class is used when working with encryption.

Use the namespace "EasyTcp.Client" for the EasyTcpClient class.

Use the namespace "EasyTcp.Server" for the EasyTcpServer class;

Example of a simple server which print the length of the received data:
```cs
using System;
using EasyTcp;
using EasyTcp.Server;

namespace EasyTcpExampleServer
{
    class Program
    {
        static void Main(string[] args)
        {
            EasyTcpServer server = new EasyTcpServer();
            /* Start a server:
             * IP: IPAddress.Any(IPv4)
             * Port: 999
             * MaxConnections: 1000
             */
            server.Start(System.Net.IPAddress.Any,999,1000);
            server.DataReceived += DataReceived;//Set event for DataReceived.

            System.Threading.Tasks.Task.Delay(-1).Wait();//Don't exit the console.
        }

        private static void DataReceived(object sender, Message e)
        {
            Console.WriteLine($"Received: {e.Data.Length} bytes");
        }
    }
}
```

Example of a simple client which send to the server: "Hey server"
```cs
using System;
using EasyTcp;
using EasyTcp.Client;

namespace EasyTcpExampleClient
{
    class Program
    {
        static void Main(string[] args)
        {
            EasyTcpClient client = new EasyTcpClient();
            /*Connect to server:
             * IP: 127.0.0.1(IPv4)
             * Port: 999
             * Timeout: 1 second
             */
            bool connected = client.Connect("127.0.0.1",999,TimeSpan.FromSeconds(1));

            if(!connected)
            {
                Console.WriteLine("Could not connect to server");
                Console.ReadKey();
                return;
            }

            client.Send("Hey server");    
            System.Threading.Tasks.Task.Delay(-1).Wait();//Don't exit the console.    
        }
    }
}
```
# More advanced
## Server
ClientConnected and ClientDisconnected handlers.
Socket is passed when event is fired.
Example:
```cs
static void Main(string[] args)
{
    EasyTcpServer server = new EasyTcpServer();

    server.ClientConnected += ClientConnected;
    server.ClientDisconnected += ClientDisconnected;

    server.Start(System.Net.IPAddress.Any, 999, 1000);
    System.Threading.Tasks.Task.Delay(-1).Wait();//Don't exit the console.
}

private static void ClientDisconnected(object sender, Socket e)
{
    Console.WriteLine("Client disconnected");
}

private static void ClientConnected(object sender, Socket e)
{
    Console.WriteLine("Client connected");
}
```
Banning/Kicking clients from the server:
```cs
static void Main(string[] args)
{
    EasyTcpServer server = new EasyTcpServer();
    server.ClientRefused += ClientRefused;

    server.BannedIPs.Add("127.0.0.1");
    server.BannedIPs.Remove("127.0.0.1");

    server.Kick(socket);
    server.Ban(socket);//Add client to the BannedIPs hashset and kick client.

    server.Start(System.Net.IPAddress.Any, 999, 1000);
    System.Threading.Tasks.Task.Delay(-1).Wait();//Don't exit the console.
}

private static void ClientRefused(object sender, RefusedClient e)
{
    Console.WriteLine("Client refused");
    Console.WriteLine($"IP: {e.IP}");
    if (e.IsBanned) Console.WriteLine("Client is banned");
}
```
Other functions:
```cs
static void Main(string[] args)
{
    EasyTcpServer server = new EasyTcpServer();
    //Display all exeptions that occurs inside the server while running.
    //If not used, the exeptions will be thrown.
    server.OnError += (object sender, Exception ex)
       => Console.WriteLine(ex.Message);

    //Start the server.
    server.Start(System.Net.IPAddress.Any, 999, 1000);

    server.Broadcast("Hey clients!");//Send a message to all clients.
    server.Send(socket, "Hey client!");//Send a message to 1 client.

    //Send a message to 1 client and return the next received message. This method will return null if time is expired.
    Message e = server.SendAndGetReply(socket, "Hey client, give me a reply!", TimeSpan.FromSeconds(1));

    foreach (Socket client in Server.ConnectedClients) { }//Get all connected clients.
    int connectedClientsCount = server.ConnectedClientsCount;//Get the number of connected clients.

    Socket listenerSocket = server.Listener;//Get the server socket.

    bool serverIsRunning = server.IsRunning;//Get the state of the server.

    server.Stop();//Stop the server.
}
```
## Client
Disconnects can be detected with an event handler but also with Client.IsConnected:
```cs
EasyTcpClient client = new EasyTcpClient();

client.OnDisconnect += (object sender, EasyTcpClient e) 
    => Console.WriteLine("Cliend disconnected");

bool connected = Client.IsConnected;
```

Disconnect from server:
```cs
EasyTcpClient client = new EasyTcpClient();
client.Connect("127.0.0.1",1000,TimeSpan.FromSeconds(1));

//Disconnect from server.
client.Disconnect(false);//This does not fire OnDisconnect.
client.Disconnect(true);//This fires OnDisconnect.
```

## Message
When receiving a message, the class Message is passed.
Message contains many funtions, Example:
```cs
private static void DataReceived(object sender, Message e)
{
    //Server: Return the sender as Socket.
    //Client: Return the client Socket.
    Socket sender = e.Socket;

    byte[] receivedData = e.Data;

    //When send a string with Client.Send(string) the string can be get like this:
    //string ReceivedString = e.GetString;

    //int receivedInt = e.GetInt; //This also works with an int and other supported variables.

    //Send a reply to the sender.
    e.Reply("Reply!");
}
```

## Encryption
EasyTcp also contains support for encryption. The encryption can be used with many algorithms.
Every send method has a Encrypted option:

Reply:ReplyEncrypted

Send:SendEncrypted

Broadcast:BroadcastEncrypted

SenAndGetReply:SenAndGetReplyEncrypted


These funtions will encrypt the passed data end then send it.
But before these functions can do that we need to set up the encryption.
The encryption can be set up like this:
```cs
EasyTcpServer server = new EasyTcpServer() { Encryption = new Encryption(Aes.Create(), PASSWORD, SALT) };
EasyTcpClient client = new EasyTcpClient() { Encryption = new Encryption(Aes.Create(), PASSWORD, SALT) };

//OR
server.Start(IP,PORT,MAXCONNECTIONS,new Encryption(Aes.Create(), PASSWORD, SALT));
client.Connect(IP,PORT,TIMEOUT, new Encryption(Aes.Create(), PASSWORD, SALT));

//OR
server.Encryption = new Encryption(Aes.Create(), PASSWORD, SALT);
client.Encryption = new Encryption(Aes.Create(), PASSWORD, SALT);
```

When received the message, the message class can decrypt them:
```cs
private static void DataReceived(object sender, Message e)
{
    byte[] receivedData = e.DataDecrypted;

    string receivedString = e.GetStringDecrypted;
    //Etc...
}
```

More advanced stuff about the encryption class can be found [here](https://github.com/GHenkje/EasyEncrypt/wiki).

# All functions and variables
Here a summary of all the functions and my documentation.
## EasyTcpServer
```cs
//Triggerd when a new client connect's.
event EventHandler<Socket> ClientConnected
//Triggerd when a client disconnect's.
event EventHandler<Socket> ClientDisconnected
//Triggerd when new data is received.
event EventHandler<Message> DataReceived
//Triggerd when an error occurs.
event EventHandler<Exception> OnError
//triggerd when a client is refused.
EventHandler<RefusedClient> ClientRefused

//Encoding to encode string's
Encoding Encoding

//Encryption class for encrypting/decrypting data.
Encryption Encryption

//refuse all ip's in this list.
HashSet<string> BannedIPs = new HashSet<string>()

//Start the server and overide encryption.
start(string IP, ushort port, int maxConnections, Encryption encryption, bool dualMode = false, ushort maxDataSize = 1024)
start(IPAddress IP, ushort port, int maxConnections, Encryption encryption, bool dualMode = false, ushort maxDataSize = 1024)

//Start the server.
Start(string IP, ushort port, int maxConnections, bool dualMode = false, ushort maxDataSize = 10240)
Start(IPAddress IP, ushort port, int maxConnections, bool dualMode = false, ushort maxDataSize = 10240)

//Return the ConnectedClients.
IEnumerable<Socket> ConnectedClients

//Return the count of ConnectedClients.
//*NOTE* This is faster then ConnectedClients.Count because this don't create a copy of the hashset.
int ConnectedClientsCount

//Return the listener socket.
Socket Listener

//Return the state of the server.
bool IsRunning

//Stop the server.
Stop()

//Kick a Socket.
Kick(Socket client) 

//Add the IP of the socket to BannedIPs and kick the client.
Ban(Socket client)

//Encrypt data(*) and send it to all clients.
BroadcastEncrypted(short data)
BroadcastEncrypted(int data)
BroadcastEncrypted(long data)
BroadcastEncrypted(double data)
BroadcastEncrypted(float data)
BroadcastEncrypted(bool data)
BroadcastEncrypted(char data)
BroadcastEncrypted(string data)
BroadcastEncrypted(byte[] data)

//Send data(*) to all connected clients.
Broadcast(short data)
Broadcast(int data)
Broadcast(long data)
Broadcast(double data)
Broadcast(float data)
Broadcast(bool data)
Broadcast(char data)
Broadcast(string data)
Broadcast(byte[] data)

//Encrypt data(*) and send it to 1 client.
SendEncrypted(Socket client, short data)
SendEncrypted(Socket client, int data)
SendEncrypted(Socket client, long data)
SendEncrypted(Socket client, double data)
SendEncrypted(Socket client, float data)
SendEncrypted(Socket client, bool data)
SendEncrypted(Socket client, char data)
SendEncrypted(Socket client, string data)
SendEncrypted(Socket client, byte[] data)

//Send data(*) to 1 client.
Send(Socket client, short data)
Send(Socket client, int data)
Send(Socket client, long data)
Send(Socket client, double data)
Send(Socket client, float data)
Send(Socket client, bool data)
Send(Socket client, char data)
Send(Socket client, string data)
Send(Socket client, byte[] data)

//Encrpt data(*) and send data to 1 client, then wait for a reply from the client.
Message SendAndGetReplyEncrypted(Socket client, short data, TimeSpan timeout)
Message SendAndGetReplyEncrypted(Socket client, int data, TimeSpan timeout)
Message SendAndGetReplyEncrypted(Socket client, long data, TimeSpan timeout)
Message SendAndGetReplyEncrypted(Socket client, double data, TimeSpan timeout)
Message SendAndGetReplyEncrypted(Socket client, float data, TimeSpan timeout)
Message SendAndGetReplyEncrypted(Socket client, bool data, TimeSpan timeout)
Message SendAndGetReplyEncrypted(Socket client, char data, TimeSpan timeout)
Message SendAndGetReplyEncrypted(Socket client, string data, TimeSpan timeout)
Message SendAndGetReplyEncrypted(Socket client, byte[] data, TimeSpan timeout)

//Send data(*) to 1 client and wait for a reply from the client.
Message SendAndGetReply(Socket client, short data, TimeSpan timeout)
Message SendAndGetReply(Socket client, int data, TimeSpan timeout)
Message SendAndGetReply(Socket client, long data, TimeSpan timeout)
Message SendAndGetReply(Socket client, double data, TimeSpan timeout)
Message SendAndGetReply(Socket client, float data, TimeSpan timeout)
Message SendAndGetReply(Socket client, bool data, TimeSpan timeout)
Message SendAndGetReply(Socket client, char data, TimeSpan timeout)
Message SendAndGetReply(Socket client, string data, TimeSpan timeout)
Message SendAndGetReply(Socket client, byte[] data, TimeSpan timeout)
```
## EasyTcpClient
```cs
//Get the client socket
Socket readonly Socket

//Triggerd when a message is received and no other data is avaible.
event EventHandler<Message> DataReceived
//Triggerd when a client disconnect's from the server.
event EventHandler<EasyTcpClient> OnDisconnect
//Triggerd when an error occurs.
event EventHandler<Exception> OnError

//Encoding to encode string's
Encoding Encoding

//Encryption class for encrypting/decrypting data.
Encryption Encryption

//Connect to server and set encryption.
bool Connect(string IP, ushort port, TimeSpan timeout, Encryption encryption, ushort maxDataSize = 1024)
bool Connect(IPAddress IP, ushort Port, TimeSpan Timeout, Encryption Encryption, ushort MaxDataSize = 1024)

//Connect to server.
bool Connect(string IP, ushort port, TimeSpan timeout, ushort maxDataSize = 10240)
bool Connect(IPAddress IP, ushort port, TimeSpan timeout, ushort maxDataSize = 10240)

//Disconnect from server.
Disconnect(bool notifyOnDisconnect = false)

//Return the connection state of the connection.
bool IsConnected

//Encrypt data(*) and send data to server.
SendEncrypted(short data)
SendEncrypted(int data)
SendEncrypted(long data)
SendEncrypted(double data)
SendEncrypted(float data)
SendEncrypted(bool data)
SendEncrypted(char data)
SendEncrypted(string data)
SendEncrypted(byte[] data)

//Send data(*) to server.
Send(short data)
Send(int data)
Send(long data)
Send(double data)
Send(float data)
Send(bool data)
Send(char data)
Send(string data)
Send(byte[] data)

//Encrypt data(*) and send data to server. Then wait for a reply from the server.
Message SendAndGetReplyEncrypted(short data, TimeSpan timeout)
Message SendAndGetReplyEncrypted(int data, TimeSpan timeout)
Message SendAndGetReplyEncrypted(long data, TimeSpan timeout)
Message SendAndGetReplyEncrypted(double data, TimeSpan timeout)
Message SendAndGetReplyEncrypted(float data, TimeSpan timeout)
Message SendAndGetReplyEncrypted(bool data, TimeSpan timeout)
Message SendAndGetReplyEncrypted(char data, TimeSpan timeout)
Message SendAndGetReplyEncrypted(string data, TimeSpan timeout)
Message SendAndGetReplyEncrypted(byte[] data, TimeSpan timeout)

//Send data(*) to server. Then wait for a reply from the server.
Message SendAndGetReply(short data, TimeSpan timeout)
Message SendAndGetReply(int data, TimeSpan timeout)
Message SendAndGetReply(long data, TimeSpan timeout)
Message SendAndGetReply(double data, TimeSpan timeout)
Message SendAndGetReply(float data, TimeSpan timeout)
Message SendAndGetReply(bool data, TimeSpan timeout)
Message SendAndGetReply(char data, TimeSpan timeout)
Message SendAndGetReply(string data, TimeSpan timeout)
Message SendAndGetReply(byte[] data, TimeSpan timeout)
```

## Message
```cs
//Server: Return the sender as Socket.
//Client: Return the client Socket.
readonly Socket Socket

//Encoding to encode string's
readonly Encoding Encoding

//Encryption class for encrypting/decrypting data.
readonly Encryption Encryption

//Return the received byte's
byte[] Data
byte[] DataDecrypted

//Convert and return the data as short(Int16).
short GetShort
short GetShortDecrypted

//Convert and return the data as int(Int32).
int GetInt
int GetIntDecrypted

//Convert and return the data as long(Int64).
long GetLong
long GetLongDecrypted

//Convert and return the data as double(Double).
double GetDouble
double GetDoubleDecrypted

//Convert and return the data as float(Single).
float GetFloat
float GetFloatDecrypted

//Convert and return the data as bool(Boolean).
bool GetBool
bool GetBoolDecrypted

//Convert and return the data as char(Char).
char GetChar
char GetCharDecrypted

//Convert and return the data as string.
string GetString
string GetStringDecrypted

//Encrypt data and send data(*) to the sender.
ReplyEncrypted(short data)
ReplyEncrypted(int data)
ReplyEncrypted(long data)
ReplyEncrypted(double data)
ReplyEncrypted(float data)
ReplyEncrypted(bool data)
ReplyEncrypted(char data)
ReplyEncrypted(string data)
ReplyEncrypted(byte[] data)

//Send data(*) to the sender.
Reply(short data)
Reply(int data)
Reply(long data)
Reply(double data)
Reply(float data)
Reply(bool data)
Reply(char data)
Reply(string data)
Reply(byte[] data)

//Return the IP of the Socket.
string ClientIP
```
## Encryption
```cs
//Create class with an already set up algorithm.
Encryption(SymmetricAlgorithm algorithm)
//Create class with an algorithm and overide the key for the selected algorithm.
Encryption(SymmetricAlgorithm algorithm, byte[] key)
//Create class and create a new key for the passed algorithm.
Encryption(SymmetricAlgorithm algorithm, string password, string salt, int iterations = 10000)
//Create class and create a new key for the passed algorithm with a fixed keysize.
Encryption(SymmetricAlgorithm algorithm, int keySize, string password, string salt, int iterations = 10000)

//Encrypt a string and decode with UTF8.
string Encrypt(string text)
//Encrypt a string.
string Encrypt(string text, Encoding encoder)
//Encrypt a byte[].
byte[] Encrypt(byte[] data)

//Decrypt a string and decode with UTF8.
string Decrypt(string text)
//Decrypt a string.
string Decrypt(string text, Encoding encoder)
//Decrypt byte[].
byte[] Decrypt(byte[] data)

//Return the current key.
byte[] GetKey()

//Create a new encryption key with PBKDF2 and a selected keysize.
static byte[] CreateKey(int keySize, string password, string salt, int iterations = 10000)
//Create a new encryption key with PBKDF2 for the selected Algorithm.
static byte[] CreateKey(SymmetricAlgorithm algorithm, string password, string salt, int iterations = 10000)
```