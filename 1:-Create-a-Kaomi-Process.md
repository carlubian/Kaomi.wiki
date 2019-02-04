A Kaomi Process is a C# class that can be instanced and executed by the Kaomi Task Host. Targeting .NET Core 3 allows a process to do almost anything.

### Requirements for a Kaomi Process
* The class containing process code must extend the abstract class KaomiProcess (if it's meant to be a continuous process) or OneTimeProcess (if it's meant to be a one-time process).
* It shouldn't define any constructors. If it does, one of the constructors must be public and have no parameters. 

Note that Kaomi Processes don't require a specific entry point, like a Main method. Even though a parameterless constructor will be invoked if present, all initialization should be done in the OnInitialize() method instead.

However, to assist in development or testing, the C# project containing a Kaomi Process can have any number of entry points, like a console Main() method or unit testing attributes.

## Kaomi Process lifecycle
This diagram represents how processes behave within Kaomi:

![Process lifecycle is supposed to go here...](https://i.imgur.com/yLWlGoj.png)

* <strong>Initialize</strong>: Invoked once when Kaomi loads the process into memory. Processes can use this step to load configuration files, connect to a database or acquire resources.
* <strong>Execute interation</strong>: Invoked on every iteration. Processes are supposed to use this step to execute a cycle of workload using the acquired resources.
* <strong>Process user messages</strong>: Invoked on every iteration if there are pending messages. If the process can respond to user commands, it should do so here. Any message can be received, so processes should not assume a particular format will arrive.
* <strong>Wait interval</strong>: Invoked after every iteration if the process is not one-time. Longer intervals can be broken down into several smaller intervals to respond to user messages in a timely fashion.
* <strong>Finalize</strong>: Invoked once when Kaomi unloads the process from memory. Processes can use this step to dispose resources or close connections and files.

### Process template
```csharp
public class CustomProcess : Kaomi.Core.Model.KaomiProcess
{
    /// <summary>
    /// OnInitialize is invoked once when the process
    /// is loaded into the Task Host. It can be used
    /// to set up resources or read configuration.
    /// </summary>
    public override void OnInitialize()
    {
        // Adjust how frequently iterations happen
        base.IterationDelay = TimeSpan.FromSeconds(5);
    }

    /// <summary>
    /// OnIteration is invoked on every iteration.
    /// If the logic held within is heavy, further
    /// iterations or user commands will be delayed.
    /// </summary>
    public override void OnIteration()
    {
        // A process can request to be finalized. No further
        // iterations will take place.
	base.RequestFinalization = true;
    }

    /// <summary>
    /// OnUserMessage is invoked when the user sends a
    /// command to this process. The current iteration
    /// must finish before commands are handled.
    /// </summary>
    public override void OnUserMessage(string message)
    {
        // If a process does not handle user commands, leave this empty.
    }

    /// <summary>
    /// OnFinalize is invoked once when the process has
    /// finished iterating and is about to be unloaded.
    /// It can be used to dispose resources.
    /// </summary>
    public override void OnFinalize()
    {
        // Note that none of these method should throw exceptions.
        // Failure to comply will result on undefined behaviour.
    }
}
```
### Dependencies and configuration files
A Kaomi Process can depend on any .NET Core 3 compatible library, but bear in mind that the library, as well as its entire dependency graph, will have to be deployed alongside the Kaomi Process (either inside a zip file or by pulling each file separately).

In addition, all processes share the same directory, so different versions of the same dependency could be overwritten by two or more processes.

Thus, it's best if processes depend on a small number of libraries only. Some commonly used functionality is exposed to processes as Kaomi Plugins. Such plugins can be used without increasing the dependency count of a process. Furthermore, only one version of each plugin will be used at any given time.

Processes can also use configuration files, provided they are deployed before attempting to access them.

### Injecting Kaomi Plugins
Kaomi processes can use the so-called Kaomi Plugins to enable special functionality. For more information, see the [Kaomi Plugin List](https://github.com/carlubian/Kaomi/wiki/Kaomi-Plugin-List) page.

An example of that is KaomiPluginConsole, that sends messages to the Server Kestrel window, useful for debugging purposes.

To inject a plugin, call the <strong>Request</strong> method in the initialization:

```csharp
public class CustomProcess : OneTimeProcess
{
    private KaomiPluginConsole Console;

    public override void OnInitialize()
    {
        Console = Request<KaomiPluginConsole>();
    }

    public override void DoWork()
    {
        Console.WriteLine("Process is executing...");
    }

    ...
}
```