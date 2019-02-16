Welcome to the EasyTcp wiki!
I am working hard on te wiki, please wait for the more advanced stuff.

First download the [nuget package](https://www.nuget.org/packages/EasyTcp/).

# Getting started
Add the namespace "EasyTcp" for the Message and Encryption class. The message class is used by the event handler DataReceived. The Encryption class is used when working with encryption.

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
When receiving a message the class Message is passed.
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

# Overloads
## EasyTcpServer
```cs
event EventHandler<Socket> ClientConnected
event EventHandler<Socket> ClientDisconnected
event EventHandler<Message> DataReceived
event EventHandler<Exception> OnError
EventHandler<RefusedClient> ClientRefused

Encoding Encoding

Encryption Encryption

HashSet<string> BannedIPs = new HashSet<string>()

start(string IP, ushort Port, int MaxConnections, Encryption Encryption, bool DualMode = false, int MaxDataSize = 10240)
start(IPAddress IP, ushort Port, int MaxConnections, Encryption Encryption, bool DualMode = false, int MaxDataSize = 10240)
Start(string IP, ushort Port, int MaxConnections, bool DualMode = false, int MaxDataSize = 10240)
Start(IPAddress IP, ushort Port, int MaxConnections, bool DualMode = false, int MaxDataSize = 10240)

IEnumerable<Socket> ConnectedClients

int ConnectedClientsCount

Socket Listener

bool IsRunning

Stop()

Kick(Socket Client) 

Ban(Socket Client)

BroadcastEncrypted(short Data)
BroadcastEncrypted(int Data)
BroadcastEncrypted(long Data)
BroadcastEncrypted(double Data)
BroadcastEncrypted(float Data)
BroadcastEncrypted(bool Data)
BroadcastEncrypted(char Data)
BroadcastEncrypted(string Data)
BroadcastEncrypted(byte[] Data)

Broadcast(short Data)
Broadcast(int Data)
Broadcast(long Data)
Broadcast(double Data)
Broadcast(float Data)
Broadcast(bool Data)
Broadcast(char Data)
Broadcast(string Data)
Broadcast(byte[] Data)

SendEncrypted(Socket Client, short Data)
SendEncrypted(Socket Client, int Data)
SendEncrypted(Socket Client, long Data)
SendEncrypted(Socket Client, double Data)
SendEncrypted(Socket Client, float Data)
SendEncrypted(Socket Client, bool Data)
SendEncrypted(Socket Client, char Data)
SendEncrypted(Socket Client, string Data)
SendEncrypted(Socket Client, byte[] Data)

Send(Socket Client, short Data)
Send(Socket Client, int Data)
Send(Socket Client, long Data)
Send(Socket Client, double Data)
Send(Socket Client, float Data)
Send(Socket Client, bool Data)
Send(Socket Client, char Data)
Send(Socket Client, string Data)
Send(Socket Client, byte[] Data)

Message SendAndGetReplyEncrypted(Socket Client, short Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(Socket Client, int Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(Socket Client, long Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(Socket Client, double Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(Socket Client, float Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(Socket Client, bool Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(Socket Client, char Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(Socket Client, string Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(Socket Client, byte[] Data, TimeSpan Timeout)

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
Socket readonly Socket

event EventHandler<Message> DataReceived
event EventHandler<EasyTcpClient> OnDisconnect
event EventHandler<Exception> OnError

Encoding Encoding

Encryption Encryption

bool Connect(string IP, ushort Port, TimeSpan Timeout, Encryption Encryption, int MaxDataSize = 10240)
bool Connect(IPAddress IP, ushort Port, TimeSpan Timeout, Encryption Encryption, int MaxDataSize = 10240)
bool Connect(string IP, ushort Port, TimeSpan Timeout, int MaxDataSize = 10240)
bool Connect(IPAddress IP, ushort Port, TimeSpan Timeout, int MaxDataSize = 10240)

Disconnect(bool NotifyOnDisconnect = false)

bool IsConnected

SendEncrypted(short Data)
SendEncrypted(int Data)
SendEncrypted(long Data)
SendEncrypted(double Data)
SendEncrypted(float Data)
SendEncrypted(bool Data)
SendEncrypted(char Data)
SendEncrypted(string Data)
SendEncrypted(byte[] Data)

Send(short Data)
Send(int Data)
Send(long Data)
Send(double Data)
Send(float Data)
Send(bool Data)
Send(char Data)
Send(string Data)
Send(byte[] Data)

Message SendAndGetReplyEncrypted(short Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(int Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(long Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(double Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(float Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(bool Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(char Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(string Data, TimeSpan Timeout)
Message SendAndGetReplyEncrypted(byte[] Data, TimeSpan Timeout)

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
readonly Socket Socket

readonly Encoding Encoding

readonly Encryption Encryption

byte[] Data
byte[] DataDecrypted

short GetShort
short GetShortDecrypted

int GetInt
int GetIntDecrypted

long GetLong
long GetLongDecrypted

double GetDouble
double GetDoubleDecrypted

float GetFloat
float GetFloatDecrypted

bool GetBool
bool GetBoolDecrypted

char GetChar
char GetCharDecrypted

string GetString
string GetStringDecrypted

ReplyEncrypted(short Data)
ReplyEncrypted(int Data)
ReplyEncrypted(long Data)
ReplyEncrypted(double Data)
ReplyEncrypted(float Data)
ReplyEncrypted(bool Data)
ReplyEncrypted(char Data)
ReplyEncrypted(string Data)
ReplyEncrypted(byte[] Data)

Reply(short Data)
Reply(int Data)
Reply(long Data)
Reply(double Data)
Reply(float Data)
Reply(bool Data)
Reply(char Data)
Reply(string Data)
Reply(byte[] Data)

string ClientIP
```
## Encryption
```cs
Encryption(SymmetricAlgorithm Algorithm)
Encryption(SymmetricAlgorithm Algorithm, byte[] Key)
Encryption(SymmetricAlgorithm Algorithm, string Password, string Salt, int Iterations = 10000)
Encryption(SymmetricAlgorithm Algorithm, int KeySize, string Password, string Salt, int Iterations = 10000)

string Encrypt(string Text)
string Encrypt(string Text, Encoding Encoder)
byte[] Encrypt(byte[] Data)

string Decrypt(string Text)
string Decrypt(string Text, Encoding Encoder)
byte[] Decrypt(byte[] Data)

static byte[] CreateKey(int KeySize, string Password, string Salt, int Iterations = 10000)
static byte[] CreateKey(SymmetricAlgorithm Algorithm, string Password, string Salt, int Iterations = 10000)
```