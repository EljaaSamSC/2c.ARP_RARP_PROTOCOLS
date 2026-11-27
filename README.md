# 2c.SIMULATING ARP /RARP PROTOCOLS
## AIM
To write a python program for simulating ARP protocols using TCP.
## ALGORITHM:
## Client:
1. Start the program
2. Using socket connection is established between client and server.
3. Get the IP address to be converted into MAC address.
4. Send this IP address to server.
5. Server returns the MAC address to client.
## Server:
1. Start the program
2. Accept the socket which is created by the client.
3. Server maintains the table in which IP and corresponding MAC addresses are
stored.
4. Read the IP address which is send by the client.
5. Map the IP address with its MAC address and return the MAC address to client.
P
## PROGRAM - ARP
## Server
~~~
import socket
s=socket.socket()
s.bind(('localhost',8000))
s.listen(5)
c, addr=s.accept()
address={"165.165.80.80":"6A:08:AA:C2", "165.165.79.1":"8A:BC:E3:FA"};
while True:
    ip=c.recv(1024).decode()
    try:
        c.send(address[ip].encode())
    except KeyError:
        c.send("Not Found".encode())
~~~
## Client
~~~
import socket
s=socket.socket()
s.connect(('localhost',8000))
while True:
    ip=input("Enter logical Address : ")
    s.send(ip.encode())
    print("MAC Address", s.recv(1024).decode())
~~~
## OUPUT - ARP
## Server.py

<img width="806" height="105" alt="image" src="https://github.com/user-attachments/assets/6a5a4f0a-bee2-414a-a30c-67b98ae2c8ff" />

## Client.py

<img width="798" height="97" alt="image" src="https://github.com/user-attachments/assets/a94083bc-f0cf-4a23-bbb4-bec3bfc1a274" />

## PROGRAM - RARP
Server
~~~
import socket
s=socket.socket()
s.bind(('localhost',9000))
s.listen(5)
c, addr=s.accept()
address={"6A:08:AA:C2":"192.168.1.100", "8A:BC:E3:FA":"192.168.1.99"};
while True:
    ip=c.recv(1024).decode()
    try:
        c. send(address[ip].encode())
    except KeyError:
        c.send("Not Found".encode())
~~~
Client
~~~
import socket
s=socket.socket()
s.connect(('localhost',9000))
while True:
    ip=input("Enter MAC Address : ")
    s.send(ip.encode())
    print("Logical Address", s.recv(1024).decode())
~~~
## OUPUT -RARP
## Server.py

<img width="802" height="76" alt="image" src="https://github.com/user-attachments/assets/d40aeccd-5f89-4e0b-9a19-48cb2053154c" />

## Client.py

<img width="805" height="128" alt="image" src="https://github.com/user-attachments/assets/14a0176c-af4c-4ed9-89b6-3ae708657717" />

## RESULT
Thus, the python program for simulating ARP protocols using TCP was successfully 
executed.
