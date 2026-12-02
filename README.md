# EX01 Developing a Simple Webserver

# Date:21/10/2026
# AIM:
To develop a simple webserver to serve html pages and display the configuration details of laptop.

# DESIGN STEPS:
## Step 1:
HTML content creation.

## Step 2:
Design of webserver workflow.

## Step 3:
Implementation using Python code.

## Step 4:
Serving the HTML pages.

## Step 5:
Testing the webserver.

# PROGRAM:
HTML
```

<!DOCTYPE html>
<html>
<head>
    <title>Simple Webserver</title>
</head>
<body>

    <h1>Fav Games</h1>

    <h3>Name: Narenth V</h3>
    <h3>Register Number: 212225233001</h3>

    <h2>List of Games</h2>

    <table border="1" cellpadding="10">
        <tr>
            <th>S.No</th>
            <th>Game Name</th>
        </tr>

        <tr><td>1</td><td>RDR 2</td></tr>
        <tr><td>2</td><td>GTA 5</td></tr>
        <tr><td>3</td><td>GTA SA</td></tr>
        <tr><td>4</td><td>GTA VC</td></tr>
        <tr><td>5</td><td>Last of Us</td></tr>
        <tr><td>6</td><td>Assassins Creed Origins</td></tr>
        <tr><td>7</td><td>AC 2</td></tr>
        <tr><td>8</td><td>GOW</td></tr>

    </table>

</body>
</html>
```

SERVER.py
```
from http.server import HTTPServer, SimpleHTTPRequestHandler

server = HTTPServer(("127.0.0.1", 8000), SimpleHTTPRequestHandler)

print("Server running at http://127.0.0.1:8000")

server.serve_forever()
```
# OUTPUT:
![alt text](<Screenshot 2026-12-01 141115.png>)
![alt text](<Screenshot 2026-12-02 092219.png>)
# RESULT:
The program for implementing simple webserver is executed successfully.
