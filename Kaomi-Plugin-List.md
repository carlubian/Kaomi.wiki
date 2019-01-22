## Kaomi Plugins
To inject a Kaomi Plugin into a process, use the Request<T>() method, as indicated in the [Create a Kaomi Process](https://github.com/carlubian/Kaomi/wiki/1:-Create-a-Kaomi-Process) page.

These are the currently available Kaomi Plugins, along with a brief description of their purpose and functionality:

### ServerConsoleOutput
This plugin exposes the Kestrel console to Kaomi Processes.

TODO Code snippet

### ConfigFileManager
This plugin allows Kaomi Processes to read and write settings to a local configuration file.

Each process will use a different file, named after the assembly context it's contained in. For example, the processes DoWorkAlpha and DoWorkBeta loaded from DoWork.dll will use DoWorkAlpha.xml and DoWorkBeta.xml 

TODO check if this is true.

TODO Code snippet