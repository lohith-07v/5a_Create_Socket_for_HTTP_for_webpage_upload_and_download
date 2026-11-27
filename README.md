# 5a_Create_Socket_for_HTTP_for_webpage_upload_and_download
### NAME:Lohith V
### REGISTER NUMBER:212225230154
## AIM :
To write a PYTHON program for socket for HTTP for web page upload and download
## Algorithm

1.Start the program.
<BR>
2.Get the frame size from the user
<BR>
3.To create the frame based on the user request.
<BR>
4.To send frames to server from the client side.
<BR>
5.If your frames reach the server it will send ACK signal to client otherwise it will send NACK signal to client.
<BR>
6.Stop the program
<BR>

## Program 

### server.py
```
import socket
s = socket.socket()
s.bind(("localhost",8081))
s.listen(1)
print("Server running...")
while True:
    c,addr = s.accept()
    request = c.recv(1024).decode()
    print("Request received")
    if "GET" in request:
        f = open("index.html","r")
        data = f.read()
        f.close()
        response = "HTTP/1.1 200 OK\n\n" + data
        c.send(response.encode())
    elif "POST" in request:
        data = request.split("\n\n")[1]
        
        f = open("upload.txt","w")
        f.write(data)
        f.close()
        c.send("HTTP/1.1 200 OK\n\nFile Uploaded".encode())
    c.close()

```


### client.py
```
import socket
s = socket.socket()
s.connect(("localhost",8081))
ch = input("1.Download 2.Upload : ")
if ch == "1":
    req = "GET / HTTP/1.1\nHost: localhost\n\n"
    s.send(req.encode())
    data = s.recv(4096)
    print(data.decode())
else:
    msg = input("Enter data to upload: ")
    req = "POST / HTTP/1.1\nHost: localhost\n\n" + msg
    s.send(req.encode())
    data = s.recv(1024)
    print(data.decode())
s.close()
```
### index.html
```
<!DOCTYPE html>
<html>
<head>
    <title>Lohith - Computer Network Lab</title>

    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #090979, #00d4ff, #090979);
            color: white;
            text-align: center;
        }

        .header {
            padding: 30px 15px;
            background: linear-gradient(90deg, #141e30, #243b55);
            border-bottom: 3px solid #00ffff;
        }

        h1 {
            color: #00ffff;
            font-size: 36px;
            text-shadow: 0 0 12px #00ffff;
        }

        .profile {
            color: #ffffff;
            font-size: 16px;
            line-height: 1.8;
        }

        .container {
            background: white;
            color: #222;
            width: 75%;
            max-width: 750px;
            margin: 35px auto;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 8px 25px rgba(0,0,0,0.3);
        }

        h2 {
            color: #6a11cb;
        }

        .experiment {
            background: linear-gradient(90deg, #6a11cb, #2575fc);
            color: white;
            padding: 18px;
            border-radius: 12px;
            font-size: 20px;
            font-weight: bold;
        }

        .methods {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
            margin: 25px 0;
        }

        .box {
            background: #eaf6ff;
            width: 180px;
            padding: 15px;
            border-radius: 12px;
            border-bottom: 5px solid #2575fc;
        }

        .box h3 {
            color: #005bea;
        }

        .download {
            border-bottom-color: #00b894;
        }

        .download h3 {
            color: #00966d;
        }

        .message {
            background: #fff3cd;
            color: #856404;
            padding: 15px;
            border-radius: 10px;
            margin-top: 20px;
        }

        footer {
            background: #141e30;
            padding: 18px;
            margin-top: 40px;
            color: #00ffff;
        }

        .highlight {
            color: #ff4d6d;
            font-weight: bold;
        }
    </style>
</head>

<body>

    <div class="header">
        <h1>WELCOME TO THE NETWORK ZONE</h1>
        <p>Explore • Connect • Communicate</p>

        <div class="profile">
            <b>Name:</b> Lohith V<br>
            <b>Register Number:</b> 212225230154<br>
            <b>Department:</b> B.Tech AI &amp; DS<br>
            <b>Subject:</b> Computer Networks Lab
        </div>
    </div>

    <div class="container">

        <h2>COMPUTER NETWORK EXPERIMENT</h2>

        <div class="experiment">
            HTTP SOCKET PROGRAMMING
        </div>

        <p style="font-size:17px; line-height:1.7;">
            Welcome to my Computer Networks practical webpage!
            This experiment demonstrates how a client and server
            communicate using HTTP through socket programming.
        </p>

        <h2>HTTP REQUEST METHODS</h2>

        <div class="methods">

            <div class="box">
                <h3>GET REQUEST</h3>
                <p>Retrieve webpages and information from the server.</p>
            </div>

            <div class="box">
                <h3>POST REQUEST</h3>
                <p>Send data from the client to the server.</p>
            </div>

            <div class="box download">
                <h3>DOWNLOAD</h3>
                <p>Receive webpage content from the server.</p>
            </div>

            <div class="box download">
                <h3>UPLOAD</h3>
                <p>Transfer files and information to the server.</p>
            </div>

        </div>

        <div class="message">
            <b>HTTP STATUS:</b> 200 OK<br>
            Connection Established Successfully!
        </div>

        <p class="highlight">
            "Connecting the World, One Packet at a Time!"
        </p>

    </div>

    <footer>
        <p>Designed by Lohith V</p>
        <p>Computer Networks Laboratory | 2026</p>
    </footer>

</body>
</html>

```
## OUTPUT

### client


![alt text](image-1.png)


### server


![alt text](image.png)


### html page


![alt text](image-2.png)


## Result
Thus the socket for HTTP for web page upload and download created and Executed
