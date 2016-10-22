**xamvvm** contains a simple but handy loging service. It's implemented as extension method of the type `Object` which makes its use very convinient.

If you want to use it you have to create object that implements `IBaseLogger` 

```C#
public interface IBaseLogger
{
    /// <summary>
    /// Logs the debug.
    /// </summary>
    /// <param name="sender">Sender.</param>
    /// <param name="message">Message.</param>
    void LogDebug(object sender, string message);

    /// <summary>
    /// Logs the info.
    /// </summary>
    /// <param name="sender">Sender.</param>
    /// <param name="message">Message.</param>
    void LogInfo(object sender, string message);

    /// <summary>
    /// Logs the error.
    /// </summary>
    /// <param name="sender">Sender.</param>
    /// <param name="ex">Ex.</param>
    /// <param name="message">Message.</param>
    void LogError(object sender, Exception ex = null, string message = null);
}
```

And assign it to the `Logger`property of `XamvvmCore`

We also provide some basic logger implmentation called `BaseLogger`which uses  `System.Debug`

so all you have to do is

```C#
XamvvmCore.Logger = new BaseLogger();

//and you cann called

anyObject.Info("My Info");
```

Which will print out the Types Name on which the log method was called and the passes Message.
