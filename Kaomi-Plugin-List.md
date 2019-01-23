## Kaomi Plugins
To inject a Kaomi Plugin into a process, use the Request<T>() method, as indicated in the [Create a Kaomi Process](https://github.com/carlubian/Kaomi/wiki/1:-Create-a-Kaomi-Process) page.

These are the currently available Kaomi Plugins, along with a brief description of their purpose and functionality:

### ServerConsoleOutput
This plugin exposes the Kestrel console to Kaomi Processes.

```csharp
public class CustomProcess : KaomiProcess
{
    private ServerConsoleOutput ServerConsole;

    public override void OnInitialize()
    {
        // Inject the plugin
        ServerConsole = Request<ServerConsoleOutput>();
    }

    public override void OnIteration()
    {
        // Use the plugin
        ServerConsole.WriteLine("Message to Kestrel window.");
        // The OutputKind parameter changes the color of the message
        // If missing, it takes light blue as a default
        ServerConsole.WriteLine("This text will be light blue.", OutputKind.Info);
        ServerConsole.WriteLine("This text will be yellow.", OutputKind.Warning);
        ServerConsole.WriteLine("This text will be red.", OutputKind.Error);    
    }

    . . .
}
```

### ConfigFileManager
This plugin allows Kaomi Processes to read and write settings to a local configuration file.

Each assembly will use a different file, named after the itself. For example, the process DoWork loaded from DoWork.dll will use DoWork.xml. 

If more than one process is instanced from the same assembly, they will all use the same file. For example, the processes DoWorkAlpha and DoWorkBeta loaded from DoWork.dll will both use DoWork.xml.

```csharp
public class ConfigClass : OneTimeProcess
{
    private ConfigFileManager Config;

    public override void OnInitialize()
    {
        Config = Request<ConfigFileManager>();
    }

    public override void DoWork()
    {
        // Read a setting
        string message = Config.Read("Message");
        
        // Write a setting
        Config.Write("SecretApiKey", "H3lloK1tty");
    }

    . . .
}
```