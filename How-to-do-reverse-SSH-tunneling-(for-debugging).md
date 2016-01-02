This is a technique for allowing one developer to log into the machine of another developer, using a server with a public IP as an intermediate - it works even if both are behind firewalls and routers. This requires both devs have the ability to log into the server in question. We will use our VPS server as the intermediate. In this case, Bob wants to log into Joe's machine.

Joe runs this:
```
ssh -f -N -T -R13579:localhost:22 joe@vps.suttacentral.net
```

This creates a tunnel to the server with an open entrance, it essentially links the debugees machine to the server via port 13579 with an encrypted two-way communications channel.

Bob runs this:
```
ssh -t bob@vps.suttacentral.net "ssh -p 13579 bob@localhost"
```

Bob should now be logged into Joe's machine - this assumes he has a user account "bob" on that computer with the required login credentials. Once logged in Bob can run something like this:
```
wall "Boo! I'm the ghost in your machine!"
```

And do anything else which his user account has the required privileges for.

# How to forward a HTTP service via an intermediate server.

It is also possible to use SSH to forward http services over multiple machines. Lets say Bob wants to use a web service running on Joe's computer on port 8000.

Joe runs:
```
ssh -C -R 4000:localhost:8000 joe@vps.suttacentral.net
```

This forward port 8000 on Joe's computer, to port 4000 on the VPS.

Bob runs:
```
ssh -C -L 8001:localhost:4000 bob@vps.suttacentral.net
```

This forwards port 4000 on the server, to port 8001 on Bob's machine.

Now Bob can point his browser at http://localhost:8001, and see exactly what Joe sees on http://localhost:8000 (note, Joe can continue to use the forwarded port).

Naturally (of course, this is SSH and Linux!) it's also possible to do this as a one-liner, assuming Joe has set up a reverse SSH tunnel which bob can use:

Bob runs:
```
ssh -T -C -L 8001:localhost:4000 bob@vps.suttacentral.net "ssh -p 13579 -N -T -C -L 4000:localhost:8000 joe@localhost"
```

This forwards port 8000 on Joe's machine, to port 8001 on Bob's machine, using port 4000 on the server as an intermediate.

Whenever using port forwarding, and especially when multiple hops and one-liners are involved it is very useful to have passwordless login using SSH keys!

## Exposing a webservice to the internet

It is also possible to use this technique to expose the web server to the internet. For example a Nginx config could be set up which proxys any request to devbox.suttacentral.net to port 4000 (on the server). Then any service forwarded to port 4000 on the server will be visible via that URL.