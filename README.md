# CHAT_APPLICATION
A simple Python socket-based chat application that allows multiple clients to connect to a server and exchange real-time messages with nicknames.
# Python Multi-Client Chat Application

A simple Python socket-based chat application where multiple clients can connect to a central server and exchange messages in real time.  
Each message is tagged with the sender’s nickname for easy identification.  

## Features
- Real-time messaging between multiple clients.
- Nickname support (messages appear as `Name: message`).
- Broadcast system so all clients see messages instantly.
- Supports any number of participants (tested with 3).
- Simple terminal interface.

## Requirements
- Python 3.x

## How to Run
   1. Start the Server
  ```bash
      python server.py
  ```
  2. Start the Client
 ```bash
      python client.py
  ```
## File Structure
  server.py  → The chat server that handles all connections.
  client.py  → The client interface for chatting.

## Port Change(if required)
  If the default port 55555 is already in use or blocked on your system:
   1. Open server.py and client.py.
   2. Find this line in both files:
            port = 55555`
   3. Change 55555 to any available port number (e.g., 60000).
   4. Save the files and run again. 
