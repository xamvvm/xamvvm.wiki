## IOC - Regsiter

```C#
XamvvmIoC.RegisterSingleton<IPlatformSpecific, PlatformSpecific>();
```

## IOS - Automatic Resolve

Pages & Page models constructors are automatically resolved into IOC registered types. 

```C#
public class MainPageModel : BasePageModel
{
    protected readonly IPlatformSpecific _platformSpecific;

    public MainPageModel(IPlatformSpecific platformSpecific)
    {
        _platformSpecific = platformSpecific;
    }
}
```

## IOC - Manual Resolve

```C#
var implementation = XamvvmIoC.Resolve< IPlatformSpecific>();
```