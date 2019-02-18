Welcome to the EasyTcp wiki!
First download the [nuget package](https://www.nuget.org/packages/EasyTcp/).

# Getting started
Add the namespace "EasyTcp" for the Message and Encryption class. The Message class is used by the event handler DataReceived. The Encryption class is used when working with encryption.

Add the namespace "EasyTcp.Client" for the EasyTcpClient class.

Add the namespace "EasyTcp.Server" for the EasyTcpServer class;

Example of a simple server wich print the length of the received data:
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
            EasyTcpServer Server = new EasyTcpServer();
            /* Start a server:
             * IP: IPAddress.Any(IPv4)
             * Port: 999
             * MaxConnections: 1000
             */
            Server.Start(System.Net.IPAddress.Any,999,1000);
            Server.DataReceived += DataReceived;//Set event for DataReceived.

            System.Threading.Tasks.Task.Delay(-1).Wait();//Don't exit the console.
        }

        private static void DataReceived(object sender, Message e)
        {
            Console.WriteLine($"Received: {e.Data.Length} bytes");
        }
    }
}
```

Example of a simple client wich send to the server: "Hey server"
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
            EasyTcpClient Client = new EasyTcpClient();
            /*Connect to server:
             * IP: 127.0.0.1(IPv4)
             * Port: 999
             * Timeout: 1 second
             */
            bool Connected = Client.Connect("127.0.0.1",999,TimeSpan.FromSeconds(1));

            if(!Connected)
            {
                Console.WriteLine("Could not connect to server");
                Console.ReadKey();
                return;
            }

            Client.Send("Hey server");    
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
    EasyTcpServer Server = new EasyTcpServer();

    Server.ClientConnected += ClientConnected;
    Server.ClientDisconnected += ClientDisconnected;

    Server.Start(System.Net.IPAddress.Any, 999, 1000);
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
    EasyTcpServer Server = new EasyTcpServer();
    Server.ClientRefused += ClientRefused;

    Server.BannedIPs.Add("127.0.0.1");
    Server.BannedIPs.Remove("127.0.0.1");

    Server.Kick(SOCKET);
    Server.Ban(SOCKET);//Add client to the BannedIPs hashset and kick client.

    Server.Start(System.Net.IPAddress.Any, 999, 1000);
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
    EasyTcpServer Server = new EasyTcpServer();
    //Display all exeptions that occurs inside the server when running.
    //If not set the exeptions will be thrown.
    Server.OnError += (object sender, Exception ex) => Console.WriteLine(ex.Message);

    //Start the server.
    Server.Start(System.Net.IPAddress.Any, 999, 1000);

    Server.Broadcast("Hey clients!");//Send a message to all clients.
    Server.Send(SOCKET, "Hey client!");//Send a message to 1 client.

    //Send a message to 1 client and return the next received message. This method will return null if time is expired.
    Message e = Server.SendAndGetReply(SOCKET, "Hey client, give me a reply!", TimeSpan.FromSeconds(1));

    foreach (Socket Client in Server.ConnectedClients) { }//Get all connected clients.
    int ConnectedClientsCount = Server.ConnectedClientsCount;//Get the number of connected clients.

    Socket ListenerSocket = Server.Listener;//Get the server socket.

    bool ServerIsRunning = Server.IsRunning;//Get the state of the server.

    Server.Stop();//Stop the server.
}
```
## Client
Disconnects can be detected with an event handler but also with Client.IsConnected:
```cs
EasyTcpClient Client = new EasyTcpClient();

Client.OnDisconnect += (object sender, EasyTcpClient e) => Console.WriteLine("Cliend disconnected");

bool Connected = Client.IsConnected;
```

Disconnect from server:
```cs
EasyTcpClient Client = new EasyTcpClient();
Client.Connect("127.0.0.1",1000,TimeSpan.FromSeconds(1));

//Disconnect from server.
Client.Disconnect(false);//This does not fire OnDisconnect.
Client.Disconnect(true);//This fires OnDisconnect.
```

## Message
When receiving a message, the class Message is passed.
Message contains many funtions, Example:
```cs
private static void DataReceived(object sender, Message e)
{
    //Server: Return the sender as Socket.
    //Client: Return the client Socket.
    Socket Sender = e.Socket;

    byte[] ReceivedData = e.Data;

    //When send a string with Client.Send(string) the string can be get like this:
    //string ReceivedString = e.GetString;

    //int ReceivedInt = e.GetInt; //This also works with an int and other supported variables.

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
EasyTcpServer Server = new EasyTcpServer() { Encryption = new Encryption(Aes.Create(), PASSWORD, SALT) };
EasyTcpClient Client = new EasyTcpClient() { Encryption = new Encryption(Aes.Create(), PASSWORD, SALT) };

//OR
Server.Start(IP,PORT,MAXCONNECTIONS,new Encryption(Aes.Create(), PASSWORD, SALT));
Client.Connect(IP,PORT,TIMEOUT, new Encryption(Aes.Create(), PASSWORD, SALT));

//OR
Server.Encryption = new Encryption(Aes.Create(), PASSWORD, SALT);
Client.Encryption = new Encryption(Aes.Create(), PASSWORD, SALT);
```

When received the message, the message class can decrypt them:
```cs
private static void DataReceived(object sender, Message e)
{
    byte[] ReceivedData = e.DataDecrypted;

    string ReceivedString = e.GetStringDecrypted;
    //Etc...
}
```

More advanced stuff about the encryption class can be found [here](https://github.com/GHenkje/EasyEncrypt/wiki).

# All functions and variables
Because it is difficult to write the perfect examples for everyone i created a simple summary of all the functions and copied my documentation.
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
start(string IP, ushort Port, int MaxConnections, Encryption Encryption, bool DualMode = false, ushort MaxDataSize = 10240)
start(IPAddress IP, ushort Port, int MaxConnections, Encryption Encryption, bool DualMode = false, ushort MaxDataSize = 10240)

//Start the server.
Start(string IP, ushort Port, int MaxConnections, bool DualMode = false, ushort MaxDataSize = 10240)
Start(IPAddress IP, ushort Port, int MaxConnections, bool DualMode = false, ushort MaxDataSize = 10240)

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
Kick(Socket Client) 

//Add the IP of the socket to BannedIPs and kick the client.
Ban(Socket Client)

//Encrypt data(*) and send it to all clients.
BroadcastEncrypted(short Data)
BroadcastEncrypted(int Data)
BroadcastEncrypted(long Data)
BroadcastEncrypted(double Data)
BroadcastEncrypted(float Data)
BroadcastEncrypted(bool Data)
BroadcastEncrypted(char Data)
BroadcastEncrypted(string Data)
BroadcastEncrypted(byte[] Data)

//Send data(*) to all connected clients.
Broadcast(short Data)
Broadcast(int Data)
Broadcast(long Data)
Broadcast(double Data)
Broadcast(float Data)
Broadcast(bool Data)
Broadcast(char Data)
Broadcast(string Data)
Broadcast(byte[] Data)

//Encrypt data(*) and send it to 1 client.
SendEncrypted(Socket Client, short Data)
SendEncrypted(Socket Client, int Data)
SendEncrypted(Socket Client, long Data)
SendEncrypted(Socket Client, double Data)
SendEncrypted(Socket Client, float Data)
SendEncrypted(Socket Client, bool Data)
SendEncrypted(Socket Client, char Data)
SendEncrypted(Socket Client, string Data)
SendEncrypted(Socket Client, byte[] Data)

//Send data(*) to 1 client.
Send(Socket Client, short Data)
Send(Socket Client, int Data)
Send(Socket Client, long Data)
Send(Socket Client, double Data)
Send(Socket Client, float Data)
Send(Socket Client, bool Data)
Send(Socket Client, char Data)
Send(Socket Client, string Data)
Send(Socket Client, byte[] Data)

//Encrpt data(*) and send data to 1 client, then wait for a reply from the client.
Message SendAndGetReplyEncrypted(Socket Client, short Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(Socket Client, int Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(Socket Client, long Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(Socket Client, double Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(Socket Client, float Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(Socket Client, bool Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(Socket Client, char Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(Socket Client, string Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(Socket Client, byte[] Data, TimeSpan Timeout)

//Send data(*) to 1 client and wait for a reply from the client.
Message SendAndGetReply(Socket Client, short Data, TimeSpan Timeout)
Message SendAndGetReply(Socket Client, int Data, TimeSpan Timeout)
Message SendAndGetReply(Socket Client, long Data, TimeSpan Timeout)
Message SendAndGetReply(Socket Client, double Data, TimeSpan Timeout)
Message SendAndGetReply(Socket Client, float Data, TimeSpan Timeout)
Message SendAndGetReply(Socket Client, bool Data, TimeSpan Timeout)
Message SendAndGetReply(Socket Client, char Data, TimeSpan Timeout)
Message SendAndGetReply(Socket Client, string Data, TimeSpan Timeout)
Message SendAndGetReply(Socket Client, byte[] Data, TimeSpan Timeout)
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
bool Connect(string IP, ushort Port, TimeSpan Timeout, Encryption Encryption, ushort MaxDataSize = 10240)
bool Connect(IPAddress IP, ushort Port, TimeSpan Timeout, Encryption Encryption, ushort MaxDataSize = 10240)

//Connect to server.
bool Connect(string IP, ushort Port, TimeSpan Timeout, ushort MaxDataSize = 10240)
bool Connect(IPAddress IP, ushort Port, TimeSpan Timeout, ushort MaxDataSize = 10240)

//Disconnect from server.
Disconnect(bool NotifyOnDisconnect = false)

//Return the connection state of the connection.
bool IsConnected

//Encrypt data(*) and send data to server.
SendEncrypted(short Data)
SendEncrypted(int Data)
SendEncrypted(long Data)
SendEncrypted(double Data)
SendEncrypted(float Data)
SendEncrypted(bool Data)
SendEncrypted(char Data)
SendEncrypted(string Data)
SendEncrypted(byte[] Data)

//Send data(*) to server.
Send(short Data)
Send(int Data)
Send(long Data)
Send(double Data)
Send(float Data)
Send(bool Data)
Send(char Data)
Send(string Data)
Send(byte[] Data)

//Encrypt data(*) and send data to server. Then wait for a reply from the server.
Message SendAndGetReplyEncrypted(short Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(int Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(long Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(double Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(float Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(bool Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(char Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(string Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(byte[] Data, TimeSpan Timeout)

//Send data(*) to server. Then wait for a reply from the server.
Message SendAndGetReply(short Data, TimeSpan Timeout)
Message SendAndGetReply(int Data, TimeSpan Timeout)
Message SendAndGetReply(long Data, TimeSpan Timeout)
Message SendAndGetReply(double Data, TimeSpan Timeout)
Message SendAndGetReply(float Data, TimeSpan Timeout)
Message SendAndGetReply(bool Data, TimeSpan Timeout)
Message SendAndGetReply(char Data, TimeSpan Timeout)
Message SendAndGetReply(string Data, TimeSpan Timeout)
Message SendAndGetReply(byte[] Data, TimeSpan Timeout)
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
ReplyEncrypted(short Data)
ReplyEncrypted(int Data)
ReplyEncrypted(long Data)
ReplyEncrypted(double Data)
ReplyEncrypted(float Data)
ReplyEncrypted(bool Data)
ReplyEncrypted(char Data)
ReplyEncrypted(string Data)
ReplyEncrypted(byte[] Data)

//Send data(*) to the sender.
Reply(short Data)
Reply(int Data)
Reply(long Data)
Reply(double Data)
Reply(float Data)
Reply(bool Data)
Reply(char Data)
Reply(string Data)
Reply(byte[] Data)

//Return the IP of the Socket.
string ClientIP
```
## Encryption
```cs
//Create class with an already set up algorithm.
Encryption(SymmetricAlgorithm Algorithm)
//Create class with an algorithm and overide the key for the selected algorithm.
Encryption(SymmetricAlgorithm Algorithm, byte[] Key)
//Create class and create a new key for the passed algorithm.
Encryption(SymmetricAlgorithm Algorithm, string Password, string Salt, int Iterations = 10000)
//Create class and create a new key for the passed algorithm with a fixed keysize.
Encryption(SymmetricAlgorithm Algorithm, int KeySize, string Password, string Salt, int Iterations = 10000)

//Encrypt a string and decode with UTF8.
string Encrypt(string Text)
//Encrypt a string.
string Encrypt(string Text, Encoding Encoder)
//Encrypt a byte[].
byte[] Encrypt(byte[] Data)

//Decrypt a string and decode with UTF8.
string Decrypt(string Text)
//Decrypt a string.
string Decrypt(string Text, Encoding Encoder)
//Decrypt byte[].
byte[] Decrypt(byte[] Data)

//Create a new encryption key with PBKDF2 and a selected keysize.
static byte[] CreateKey(int KeySize, string Password, string Salt, int Iterations = 10000)
//Create a new encryption key with PBKDF2 for the selected Algorithm.
static byte[] CreateKey(SymmetricAlgorithm Algorithm, string Password, string Salt, int Iterations = 10000)
```