# 3b.CREATION FOR CHAT USING TCP SOCKETS
## AIM
To write a python program for creating Chat using TCP Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python
2. Create a socket connection to using the socket module.
3. Send message to the client and receive the message from the client using the Socket module in
 server
4. Send and receive the message using the send function in socket.
## PROGRAM:
## Server:
```

import socket

# Create TCP socket
server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Define host and port
host = '127.0.0.1'
port = 12345

# Bind socket
server.bind((host, port))

# Listen for client
server.listen(1)

print("Chat Server is waiting for connection...")

# Accept client connection
client, address = server.accept()

print("Connected to:", address)
print("Start chatting! Type 'exit' to stop.")

while True:
    # Receive message from client
    message = client.recv(1024).decode()

    if message.lower() == 'exit':
        print("Client disconnected.")
        break

    print("Client:", message)

    # Send reply to client
    reply = input("Server: ")
    client.send(reply.encode())

    if reply.lower() == 'exit':
        break

# Close sockets
client.close()
server.close()

print("Chat Server closed.")
```

## client:
```

import socket

# Create TCP socket
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Define server address
host = '127.0.0.1'
port = 12345

# Connect to server
client.connect((host, port))

print("Connected to Chat Server!")
print("Start chatting! Type 'exit' to stop.")

while True:
    # Send message to server
    message = input("Client: ")
    client.send(message.encode())

    if message.lower() == 'exit':
        break

    # Receive reply from server
    reply = client.recv(1024).decode()

    if reply.lower() == 'exit':
        print("Server disconnected.")
        break

    print("Server:", reply)

# Close socket
client.close()

print("Chat Client closed.")
```

## OUPUT:
<img width="1917" height="1130" alt="image" src="https://github.com/user-attachments/assets/dd3e484c-3b12-43da-a24b-cdcd9c115a0b" />
<img width="1917" height="1198" alt="image" src="https://github.com/user-attachments/assets/cebec080-1a8d-43c4-8649-5f77796a333b" />

## RESULT
Thus, the python program for creating Chat using TCP Sockets Links was successfully 
created and executed.
