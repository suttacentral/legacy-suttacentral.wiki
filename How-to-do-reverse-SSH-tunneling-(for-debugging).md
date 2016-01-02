This is a technique for allowing one developer to log into the machine of another developer, using a server with a public IP as an intermediate - it works even if both are behind firewalls and routers. This requires both devs have the ability to log into the server in question. We will use our VPS server as the intermediate.

The debugee runs this:
```
ssh -f -N -T -R13579:localhost:22 USER@vps.suttacentral.net
```

This creates a tunnel to the server with an open entrance, it essentially links the debugees machine to the server via port 13579 with an encrypted two-way communications channel.

The debugger runs this:
```
ssh -t USER@vps.suttacentral.net "ssh -p 13579 USER@localhost"
```

Debugger should now be loged into debugees machine - assuming they have the required password or ssh keys to log into the named user. Once logged in they can run something like this:
```
wall "Boo! I'm the ghost in your machine!"
```

And do anything else which the user account they have access to is privileged to do.

# How to forward a HTTP service via an intermediate server.

It is also possible to use SSH to forward http services over multiple machines. Lets say we have two devs, Joe and Bob. Bob wants to use a web service running on Joe's computer.

Joe:
ssh -C -R 4000:localhost:8000 joe@vps.suttacentral.net

This forward port 8000 on the Joe's computer, to port 4000 on the VPS.

Bob:
ssh -C -L 8001:localhost:4000 bob@vps.suttacentral.net

This forward port 4000 on the server, to port 8001 on Bob's machine.

Now Bob can point his browser at http://localhost:8001, and see exactly what Joe sees on http://localhost:8000

It is also possible to use this technique to expose the web server to the internet. For example, a Nginx config could be set up which proxys any request to joe.suttacentral.net to port 4000 (on the server), which would then show the web service running at port 8000 on Joe's computer.