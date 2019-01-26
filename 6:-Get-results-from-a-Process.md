### Process results
A Kaomi Process can produce results in the form of string messages. Those results are then consumed when a client requests them.

Every process can store up to 200 results. If no clients request results from it by that point, the oldest results will be removed to make way for the most recent ones.

To store a result, use the NotifyResult() method. Normally, processes will produce results during their iteration phases, but it's possible to store results during initialization, or as a response to a user command.

```csharp
public void Todo()
{
    // This snippet is a work in progress
}
```

Note that when a process finalizes and is removed from memory, all pending results are discarded. As a consequence, One-Time processes can't normally produce results, as they are unloaded immediately after their only iteration.