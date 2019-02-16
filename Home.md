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
Banning/Kicking clients from the server.
Example:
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



