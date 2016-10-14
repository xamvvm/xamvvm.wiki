## PageFactory Basics

### Pages and PageModels

`PageFactory` uses `Pages` and `PageModels`. 

- Every `Page` has to implement `IBasePage<PageModelType>`, the generic argument is a `PageModel` type that should be instantiated and linked to the page when the page is created.
- Every `PageModel` must implement `INotifyPropertyChanged` or derive from a type that does.
- If you want to use automatic page registration your PageModel has to have a parameterless otherwise you will need to use manual registration.

There are no other requirements.

### Bootstrapping PageFactory

Before you can use PageFactory you have to create a concrete Factory instance and register it as Factory to use from now on.

The most basic way is:

```C#
var factory = new XamarinFormsPageFactory(this);
PageFactory.SetCurrentFactory(factory);
```

PageFactory will scan the current asambly for Pages and matching PageModels and register them. 
*Only ViewModels with a para construtor can be registered by this way.*

More on initialization and registration you kan find [here](Registration)

### Displaying your MainPage

```C#
public App()
{
	InitializeComponent();

	var factory = new XamarinFormsPageFactory(this);

	PageFactory.SetCurrentFactory(factory);

	MainPage = this.GetPageFromCache<MainNavigationPageModel>() as NavigationPage;
}
```

In most cases you won't need the static `PageFactory` object as all Methods are called as extension methods. (That we can even use them from our App class is due to the fact that Application implements `INotifyPropertyChanged`)

Some basic `PageFactory` methods you should know: 

- **`GetPageFromCache<TPageModel>()`** - Gets (or creates) cached Page instance.
- **`GetPageAsNewInstance<TPageModel>()`** - Creates a new Page Instance. New instance can replace existing cached Page instance (`bool saveOrReplaceInCache` argument).

[Cache](Caching) can hold only one instance of PageModel of the same type (with its Page). You can remove cache for a PageModel type or replace it with another instance.

#### Example:
```C#
var page = this.GetPageAsNewInstance<HomePageModel>(saveOrReplaceInCache: true);
var theSamePageFromCache = this.GetMessagablePageFromCache<HomePageModel>();
```

#### Navigating

To [navigate](Navigation) use this methods:

- PageModel extension methods: `PushPage`, `PopPage`, `InsertPageBefore`, `RemovePage`, `PopPagesToRoot`, `SetNewRootAndReset`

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


### PageFactoryCommand, IPageFactoryCommand
- Generic PCL ICommand implementation
- Supports generic command parameters