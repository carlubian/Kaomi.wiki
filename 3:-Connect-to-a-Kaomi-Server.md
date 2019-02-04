There are different ways to communicate with a Kaomi Server:

## Manually make REST calls to the server
Use a web browser or another similar mechanism to make low-level HTTP requests to the server endpoint. Although with little overhead, this method can be somewhat clunky.

## Write a self-contained client app
Write an app that hides the REST calls behind a nicer user interface. More comfortable for the end user, but one still has to implement all the low level details and data (de)serialization.

## Write a client app using Kaomi.Client
Kaomi.Client wraps all the HTTP handling and JSON serializing, offering high level methods to simplify development of clients.

### Connect to a Kaomi Server
With the IP and port of the server, the client can attempt a connection:
```csharp
string ip = "127.0.0.1";
int port = 5000;

var server = KaomiServer.ConnectTo(ip, port);
```
To check whether the endpoint actually has a server listening, check the .IsListening() method:
```csharp
var isListening = server.IsListening();
```

### Work with assemblies
To list all loaded assemblies in the server, use the .AllAssemblies() method. Then, call .Valid() on the returned type to check if the query was successful. If so, the list of assemblies can be reached through the .AssemblyList property:
```csharp
var assemblies = server.AllAssemblies();
if (assemblies.Valid())
    var list = assemblies.AssemblyList;
```

To load a new assembly into the server, use the .LoadAssembly() method (provided the assembly file is already in the server execution directory. Otherwise, call .PullFromUri() first to download it). Note that the method returns an instance of KaomiAssembly:
```csharp
// server.PullFromUri("DoWork.dll", new Uri("http://foo.com/DoWork.dll"));
var assembly = server.LoadAssembly("DoWork.dll");
```

To unload an assembly from memory, call the .Unload() method on the assembly itself:
```csharp
assembly.Unload();
```

### Work with processes
To list all processes owned by an assembly, use the .AllProcesses() method. Then, call .Valid() on the returned type to check if the query was successful. If so, the list of processes can be reached through the .ProcessList property:
```csharp
var processes = assembly.AllProcesses();
if (processes.Valid())
    var list = processes.ProcessList;
```

To instance a new process, call the .InstanceProcess() method on the assembly. Note that the method returns an instance of KaomiProcess:
```csharp
var process = assembly.InstanceProcess("DoWorkProcess");
```

To check if a process has results (and get them), use the .HasResults() and .GetResults() methods, respectively:
```csharp
var pending = process.HasResults();
if (!pending.Valid() || !pending.HasResults)
    return;

var results = process.GetResults();
if (results.Valid())
{
    var number = results.Count;
    var list = results.Results;
}
```

To send a message to a process, use the .SendMessage() method:
```csharp
var message = "Client says hello!";
process.SendMessage(message);
```

### Other functionality
Note that the Kaomi graph not only can be traversed from Server to Assembly and from Assembly to Process, but also in reverse:
```csharp
KaomiProcess process; // Assumed to have an assigned value
KaomiAssembly assembly = process.Assembly;
KaomiServer server = assembly.Server;
```

***

## Reference client
At some point there will be a reference implementation of a Kaomi Client. This will be project independent, theoretically usable with all servers, and exposing all functionality.