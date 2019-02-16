Welcome to the EasyTcp wiki!
I am working hard on te wiki, please wait for the more advanced stuff.

First download the [nuget package](https://www.nuget.org/packages/EasyTcp/).

# Getting started
Add `using EasyTcp;` for the Message and Encryption class. The message class is used by the event handler DataReceived.

Add `using EasyTcp.Client;` for the EasyTcpClient class.

Add `using EasyTcp.Server;` for the EasyTcpServer class;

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