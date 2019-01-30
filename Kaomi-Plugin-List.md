## Kaomi Plugins
To inject a Kaomi Plugin into a process, use the Request<T>() method, as indicated in the [Create a Kaomi Process](https://github.com/carlubian/Kaomi/wiki/1:-Create-a-Kaomi-Process) page.

These are the currently available Kaomi Plugins, along with a brief description of their purpose and functionality:

### KaomiPluginConsole
This plugin exposes the Kestrel console to Kaomi Processes.

```csharp
public class CustomProcess : KaomiProcess
{
    private KaomiPluginConsole Console;

    public override void OnInitialize()
    {
        // Inject the plugin
        Console = Request<KaomiPluginConsole>();
    }

    public override void OnIteration()
    {
        // Use the plugin
        Console.WriteLine("Message to Kestrel window.");
        // The OutputKind parameter changes the color of the message
        // If missing, it takes light blue as a default
        Console.WriteLine("This text will be light blue.", OutputKind.Info);
        Console.WriteLine("This text will be yellow.", OutputKind.Warning);
        Console.WriteLine("This text will be red.", OutputKind.Error);    
    }

    . . .
}
```

### KaomiPluginConfiguration
This plugin allows Kaomi Processes to read and write settings to a local configuration file.

Each assembly will use a different file, named after the itself. For example, the process DoWork loaded from DoWork.dll will use DoWork.xml. 

If more than one process is instanced from the same assembly, they will all use the same file. For example, the processes DoWorkAlpha and DoWorkBeta loaded from DoWork.dll will both use DoWork.xml.

```csharp
public class ConfigClass : OneTimeProcess
{
    private KaomiPluginConfiguration Config;

    public override void OnInitialize()
    {
        Config = Request<KaomiPluginConfiguration>();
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