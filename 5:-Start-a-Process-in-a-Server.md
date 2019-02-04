### Requirements
To instance and run a process inside a Kaomi Server, the assembly containing said project must be loaded beforehand. In addition, any dependencies and configuration files required by the project must have been deployed alongside it.

### Things to keep in mind
At any given time, every process running in a Kaomi Server must have a unique name. Note that assembly name has no effect on process name, so AssemblyOne.dll/WorkProcess and AssemblyTwo.dll/WorkProcess will conflict.

In case of such conflicts, the earliest instanced process will win, and all subsequent attempts to instance processes with the same name will fail.

Once a process is finalized and unloaded from memory, its name is released and can be used by other processes (or by itself, if it's loaded again).