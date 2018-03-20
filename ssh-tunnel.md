REMOTE_PORT - port of the service you need on the PIK06 machine, 80 for HTTP, 443 for HTTPS, 8080 for Jenkins (default) etc.

LOCAL_PORT - any port free on your local machine eg. 1234

PIK_SERVER - address of the PIK06 machine

PW_SERVER - address of a PW machine you have ssh access to

USER - account you have on the PW machine

## Windows
1. Install and run [putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
2. Create a session to connect to a PW server via SSH
3. Go to Connections -> SSH -> Tunnels
4. Add a new forwarded port with Source port = LOCAL_PORT, Destination = PIK_SERVER:REMOTE_PORT and Local and Auto fields checked.
5. Add as many ports as you need
6. Save the session and connect

## Linux/Mac OS X
`ssh -L LOCAL_PORT:PIK_SERVER:REMOTE_PORT -N USER@PW_SERVER`

You can specify multiple ports in one command too

`ssh -L LP1:PIK_SERVER:RP1 -L LP2:PIK_SERVER:RP2 -L LP3:PIK_SERVER:RP3 -N USER@PW_SERVER`

As long as the secure shell is connected and running, localhost:LOCAL_PORT will direct all traffic to PIK_SERVER:REMOTE_PORT through PW_SERVER.
