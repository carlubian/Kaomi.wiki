A Kaomi Server can receive processes in two different ways:
* Manually deploy the process assembly into the server executing directory.
* Asking the server to pull the assembly from a URL.

### Manual deployment
Simply copy the process assembly, as well as any dependency and configuration file to the same directory where the Kaomi.WebAPI executable is found.

### Deploy from URI
The Kaomi Server can pull assemblies stored in the cloud, provided it receives a URI pointing directly to them. In addition, it can automatically extract zip files, to ease deployment of processes with dependencies and configuration files.