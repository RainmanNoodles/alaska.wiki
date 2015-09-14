Alaska has been in development for several years. Currently I do not know when it will be ready for even an initial public release. (see below)

The basic concept is that some people cannot set up their servers on a public IP address and/or do not have the ability to open ports, so an external proxy server needs to be able to handle the requests. This is also handy if the server's location should be hidden; for example, you could run a server from home and never reveal your IP address.

This works by letting the server tunnel out to an external server, like a VPS. The VPS opens ports on behalf of the main server, and all requests and responses are tunneled through. SSH is used to provide this functionality.

The main problems are twofold. The SSH connection sometimes fails. This can be remedied by a script that automatically reconnects to the external server. The tunnels can also be difficult to manage. Specifically, with my current solution, adding or modifying one tunnel port would require restarting them all, and would cut off all existing sessions on all services.

Alaska's development is still in the planning stages, mainly because I have already written a restart script that works consistently, and I have found I don't need to change the tunnels often enough to concern myself with the second problem. For now, this is just a placeholder and a reminder of what I intended to do.