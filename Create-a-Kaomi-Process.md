A Kaomi Process is a class that can be instanced and executed by the Kaomi Task Host. Targeting .NET Core 3 allows a process to do almost anything.

### Requirements for a Kaomi Process
* The class containing process code must extend the abstract class KaomiProcess (if it's meant to be a continuous process) or OneTimeProcess (if it's meant to be a one-time process).
* It shouldn't define any constructors. If it does, one of the constructors must be public and have no parameters.