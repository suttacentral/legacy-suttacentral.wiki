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