### Possible colour for server text messages
Once a Kaomi server is launched, the Kestrel console window will start displaying text messages in different colours. These are the currently possible ones:

* ![#788088](https://placehold.it/15/788088/000000?text=+) Grey: These messages come from Kestrel or the .NET Core runtime itself.
* ![#003c92](https://placehold.it/15/003c92/000000?text=+) Blue: Should start with [SYSTEM], and indicates a message coming from Kaomi or one of its internal processes.
* ![#0d98ba](https://placehold.it/15/0d98ba/000000?text=+) Cyan: May be originated from any process, and should indicate inconsequential information.
* ![#ecb300](https://placehold.it/15/ecb300/000000?text=+) Yellow: May be originated from any process, and should indicate a warning or other similar situation.
* ![#aa0000](https://placehold.it/15/aa0000/000000?text=+) Red: May be originated from any process, and should indicate an error or other exceptional situation.

### Development note
Currently, any process can take any colour by manually using Console.ForegroundColor. Maybe the Console class should be somehow hidden or disabled from Kaomi Processes. Also, the system should automatically remove the [SYSTEM] prefix, if present.

Note: Maybe simply redirecting the output stream to somewhere else, and only letting it point to the standard stream inside ServerConsoleOutput.WriteLine().