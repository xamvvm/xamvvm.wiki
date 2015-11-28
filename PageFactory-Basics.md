## PageFactory Basics

### Pages and ViewModels

`PageFactory` uses `Pages` and `ViewModels`. 

- Every `Page` implements `IBasePage<INotifyPropertyChanged>`, the generic argument is a `ViewModel` type
- Every `ViewModel` must implement `INotifyPropertyChanged` (if only `Page` has to receive messages) or `IBaseMessagable` (if both `Page` and `ViewModel` have to receive messages). 
- If ViewModel doesn't have a default parameterless constructor Page has to override ViewModelInitializer method. It has to return a new instance of ViewModel (it's used for Page ViewModel initialization)

There are no other requirements.

### PageFactory Factory instance

You can get PageFactory instance:

- using **`PageFactory`** property in `Page` or `ViewModel` (if it inherits from `BaseViewModel`)
- using static class property: **`PF.Factory`**

Some basic `PageFactory` methods you should know: 

- **`GetPageFromCache<TViewModel>()`** - Gets (or creates) cached Page instance.
- **`GetMessagablePageFromCache<TViewModel>()`** - Gets (or creates) cached Page instance with ViewModel messaging support.
- **`GetPageAsNewInstance<TViewModel>()`** - Creates a new Page Instance. New instance can replace existing cached Page instance (`bool saveOrReplaceInCache` argument).
- **`GetMessagablePageAsNewInstance<TViewModel>()`** - Creates a new Page Instance with ViewModel messaging support. New instance can replace existing cached Page instance (`bool saveOrReplaceInCache = false` method parameter).

Cache can hold only one instance of ViewModel of the same type (with its Page). You can remove cache for a ViewModel type or replace it with another instance.

#### Example:
```C#
var page = PageFactory.GetPageAsNewInstance<HomeViewModel>(saveOrReplaceInCache: true);
var theSamePageFromCache = PageFactory.GetMessagablePageFromCache<HomeViewModel>();
```
### ViewModels
- ViewModel must implement `INotifyPropertyChanged` or `IBaseMessagable`
- If you want to receive messages also on ViewModel it must also implement `IBaseMessagable` interface (without it, only Page can receive messages)
- `BaseViewModel` class implements both interfaces
- You can get the Page from ViewModel:
  -  Static methods: `GetPageByViewModel` or `GetMessagablePageByViewModel`
  -  Extension methods `.GetPage()` and `.GetMessagablePage()`
- All pages have access to their ViewModels through `ViewModel` property 
- If ViewModel doesn't have a default parameterless constructor Page has to override ViewModelInitializer method. It has to return a new instance of ViewModel (it's used for Page ViewModel initialization)

### Messaging

All PageFactory `Pages` have messaging enabled. If you also want `ViewModel` to receive messages it must implement `IBaseMessagable` interface (`BaseViewModel` does it). 

#### Receiving messages

To receive messages just override `PageFactoryMessageReceived` method (either on Page or ViewModel):

```C#
public override void PageFactoryMessageReceived(string message, object sender, object arg)
{
  Console.WriteLine("HomeViewModel received {0} message from {1} with arg = {2}",  
	  message, sender == null ? "null" : sender.GetType().ToString(), arg ?? "null");
}
```

#### Sending messages

To send messages use:

- PageFactory static methods: `SendMessageByPage`, `SendMessageByViewModel`, `SendMessageToCached`
- Page extension methods: `SendMessageToPageAndViewModel`, `SendMessageToViewModel`, `SendMessageToPage`

```C#
PageFactory.GetMessagablePageAsNewInstance<HomeViewModel>()
  .SendMessageToPageAndViewModel("Message", this, "arg")
  
PageFactory.GetPageFromCache<DetailsViewModel>()
	.SendMessageToPage("Message", this, "arg");
```

```C#
PageFactory.SendMessageToCached<HomeViewModel>(
	MessageConsumer.PageAndViewModel, "Message", this, "arg");

var page = PageFactory.GetPageFromCache<DetailsViewModel>();
PageFactory.SendMessageToPage(Pages, "Message", this, "arg");
```

### Navigation

#### Navigating

To navigate use this methods:

- PageFactory static methods: `PushPageAsync`, `PopPageAsync`, `InsertPageBefore`, `RemovePage`, `PopPagesToRootAsync`, `SetNewRootAndReset`
- Page extension methods: `PushPage`, `PopPage`, `InsertPageBefore`, `RemovePage`, `PopPagesToRoot`, `SetNewRootAndReset`

```C#
var page = PageFactory.GetPageAsNewInstance<DetailsPage>().PushPage();
await Task.Delay(5000);
page.PopPage();
```

```C#
var page = PageFactory.GetPageAsNewInstance<DetailsPage>();
await PageFactory.PushPageAsync(page);
await Task.Delay(5000);
await PageFactory.PopPageAsync();
```

#### Navigation interception

You can intercept navigation. Just override one of this `Page` methods:

- `PageFactoryPushed`, `PageFactoryPopped`, `PageFactoryRemoved`, `PageFactoryInserted` - called after successful navigation
- `PageFactoryPushing`, `PageFactoryPopping`, `PageFactoryRemoving`, `PageFactoryInserting` - called before navigation. If `false` is returned, navigation will be cancelled
- `PageFactoryRemovingFromCache` - called when the page is being removed from cache

```C#
public override void PageFactoryPopped()
{
	// Removes Page instance from PageFactory cache (it will be no longer needed)
	this.RemovePageInstanceFromCache();
}
```

```C#
public override bool PageFactoryPushing()
{
	// Page cannot be pushed if SomeCheckIsValid condition isn't met!!!
	if (!SomeCheckIsValid)
		return false;

	return true;
}
```

### PageFactoryCommand, IPageFactoryCommand
- Generic PCL ICommand implementation
- Supports generic command parameters