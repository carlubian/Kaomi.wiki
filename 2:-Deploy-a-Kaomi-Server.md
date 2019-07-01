### Obtaining the Kaomi Server executable
For now, publish Kaomi.WebAPI from within Visual Studio. In the future, a fancier mechanism is to be expected.

### Set up a remote machine
Manually place the server files on a remote machine, inside a directory that doesn't require special write permissions. Usually the Program Files directory has such requirements, so deploy the files to the desktop or documents folder, for example.

By default, Kaomi.WebAPI uses port <kbd>5005</kbd> to place the server endpoint. This is configurable in the <kbd>Kaomi.WebAPI.xml</kbd> file, which should be located in the root of the server folder.

Next, configure the firewall to allow inbound (in theory, outbound connections are not needed) TCP connections on the correct port.

### Test the server deployment
Run the Kaomi.WebAPI.exe file. A console window should appear, with some colorful messages. Hopefully none of them is red. (This is all temporary content).

First, open a browser window in the same machine, and navigate to <code>http://localhost:5000/Kaomi</code>. You should see a text message reporting that the server is working.

Next, find the IP Address for that machine, and move to a different machine. There, open a browser window and navigate to <code>http://128.128.0.0:5000/Kaomi</code> (replacing 128.128.0.0 with your own IP Address). The same text message should appear.

At this point, the Kaomi Server is functional and ready to start working.

### Configure the server to run on startup
TODO There will be an explanation here about how to make the server start every time the machine boots.