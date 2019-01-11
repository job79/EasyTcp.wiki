```cs
using System;
using System.Threading.Tasks;
using HenkTcp;

namespace async_TcpClient
{
    class Program
    {
        static HenkTcpClient Client = new HenkTcpClient();

        static void Main(string[] args)
        {
            /* Event Hanlers,
             * 
            EventHandler<Message> DataReceived
             * Will be called if client received data from server.
             * 
            EventHandler<HenkTcpClient> OnDisconnect
             * Will be called if client disconnects from the server.
             */

            //Set EventHandlers:
            Client.DataReceived += DataReceived;
            Client.OnDisconnect += Disconnected;
            //EventHandlers can also be set like this:
            //NOTE, if a event is set like this it can't be removed, but here it isn't a problem.
            Client.OnError += (object sender, Exception e) => { Console.WriteLine(e.ToString()); };

            /* Connect
             * Connect to a server without encryption.
            bool Connect(string Ip, int Port, TimeSpan Timeout, int BufferSize = 1024)
             * Connect to a server with encryption.
             * If keysize is equal to 0 HenkTcp will automatically get the right KeySize.
            bool Connect(string Ip, int Port, TimeSpan Timeout, string Password, string Salt = "HenkTcpSalt", int Iterations = 10000, int KeySize = 0, int BufferSize = 1024)
            bool Connect(string Ip, int Port, TimeSpan Timeout, SymmetricAlgorithm Algorithm, byte[] EncryptionKey, int BufferSize = 1024)
             */
            //Example:
            //Connect to 127.0.0.1/52525 witch can take max 1 second with a password and salt for the encryption.
            if (Client.Connect("127.0.0.1", 52525, TimeSpan.FromSeconds(1), "password", "YourSalt"))
            {
                //Connect with a key advanced way
                //Create a key of 256 bits(32 bytes) with 100000 interation(using PBKDF2) and with Password/Salt.
                ///byte[] Key = Encryption.CreateKey(Aes.Create(),"password","YourSalt",100000,32);
                ///Client.Connect("127.0.0.1", 52525, TimeSpan.FromSeconds(1), Aes.Create(),Key);

                //Connect without encryption:
                //Client.Connect("127.0.0.1", 52525, TimeSpan.FromSeconds(1));

                /* Set encryption
                 * Encryption can also be changed/enabled with SetEncryption.
                SetEncryption(string Password, string Salt = "HenkTcpSalt", int Iterations = 10000, int KeySize = 0)
                SetEncryption(SymmetricAlgorithm Algorithm, byte[] EncryptionKey)
                 */

                /* Disconnect
                 * Disconnect from server.
                Disconnect(bool NotifyOnDisconnect = false)
                 * NotifyOnDisconnect will trigger the event handler for disconnect if set to true.
                 * IT WILL NOT TRIGGER IF SET TO FALSE(AUTO).
                 */

                /* IsConnected
                 * Get the state of the Client.
                 bool IsConnected
                 */

                /* Send
                 * Send data to server.
                Send(string Data)               UTF8 will be used for strings
                Send(byte[] Data)
                 * 
                 * SendEncrypted
                 * Send data to server.
                 * The message will be encrypted with our selected algorithm/key.
                SendEncrypted(string Data)      UTF8 will be used for strings
                SendEncrypted(byte[] Data)
                 */
                //Example:
                ///Client.Send("Hello World!");
                ///Client.SendEncrypted("Hello World!");

                /* SendAndGetReply
                 * Send data to server and wait for a reply. 
                Message SendAndGetReply(string Text, TimeSpan Timeout)              UTF8 will be used for strings
                Message SendAndGetReply(byte[] Data, TimeSpan Timeout)
                 *
                 * SendAndGetReplyEncrypted
                 * Send data to server and wait for a reply.
                 * The message will be encrypted with our selected algorithm/key.
                Message SendAndGetReplyEncrypted(string Text, TimeSpan Timeout)     UTF8 will be used for strings
                Message SendAndGetReplyEncrypted(byte[] Data, TimeSpan Timeout)
                 */

                //!~Infinite wait~!
                Task.Delay(-1).Wait();
            }
            else { Console.WriteLine("Could not connect..."); Console.ReadLine(); }
        }

        private static void Disconnected(object sender, HenkTcpClient e)
        {
            Console.WriteLine("Disconnected from server");
        }

        private static void DataReceived(object sender, Message e)
        {
            /* TcpClient
             * Get the TcpClient who send the message.
            readonly TcpClient TcpClient;
             */

            /* Data
             * Get the Received Data.
            readonly byte[] Data;
             */

            /* DecryptedData
             * Get the Received Data decrypted.
            byte[] DecryptedData;
             * IF ALGORITHM/KEY IS INCORRECT DECRYPTEDDATA WILL RETURN NULL.
             */

            /* MessageString
             * Get the received string.
             string MessageString;              UTF8 will used for strings
             */

            /* DecryptedMessageString
             * Get the received string decrypted.
             string DecryptedMessageString;     UTF8 will used for strings
             * IF ALGORITHM/KEY IS INCORRECT DECRYPTEDMESSAGESTRING WILL THROW AN ERROR.
             */

            /* ClientIP
             * Get the Ip of the TcpClient who send the message.
             */

            /* Reply
             * Send data back to Client.
            Reply(string data)                  UTF8 will used for strings
            Reply(byte[] data)

             * ReplyEncrypted
             * Send data back to Client encrypted.
            ReplyEncrypted(string Data)         UTF8 will used for strings
            ReplyEncrypted(byte[] Data)
             */

            Console.WriteLine($"Received: {e.MessageString}");
        }
    }
}