### Pages and PageModels

**xamvvm** uses `Pages` and `PageModels`. 

- Every `Page` has to implement `IBasePage<PageModelType>`, the generic argument is a `PageModel` type that should be instantiated and linked to the page when the page is created.
- Every `PageModel` must implement `IBasePageModel` (which is actually just an empty interface) or derive from a type that does.
- If you want to use automatic page registration your PageModel has to have a parameterless constructor otherwise you will need to use manual registration.

There are no other requirements.

### Bootstrapping **xamvvm**

Before you can use **xamvvm** you have to create a concrete IBaseFactory instance and register it as factory to use from now on.

The most basic way is:

```C#
var factory = new XamarinFormsPageFactory(this);
XamvvmCore.SetCurrentFactory(factory);
```

The PageFactory will scan the current assembly for Pages and matching PageModels and register them. 
**Only ViewModels with a parameterless construtor can be registered in this way.**

More on initialization and registration you can find [here](Registration)

### Displaying your MainPage

```C#
public App()
{
	InitializeComponent();

	var factory = new XamarinFormsPageFactory(this);

	XamvvmCore.SetCurrentFactory(factory);

	MainPage = this.GetPageFromCache<MainNavigationPageModel>() as NavigationPage;
}
```

In most cases you won't need the static `XamvvmCore` object because most Methods are available as extension methods. (That we can even use them from our App class is due to the fact that we have the most useful availablebased on the `Application` type)

Some basic **xamvvm** methods you should know: 

- **`GetPageFromCache<TPageModel>()`** - Gets (or creates) a cached Page and liked PageModel instance.
- **`GetPageAsNewInstance<TPageModel>()`** - Creates a new Page and PageModel instance. New instance can replace existing cached Page instance (`bool saveOrReplaceInCache` argument).

The [Cache](Caching) can hold only one instance of a PageModel of the same type (with its Page). You can remove cached instances for a PageModel type or replace it with another instance.

#### Example:
```C#
var page = this.GetPageAsNewInstance<HomePageModel>(saveOrReplaceInCache: true);
var theSamePageFromCache = this.GetMessagablePageFromCache<HomePageModel>();
```

#### Navigating

To [navigate](Navigation) use this PageModel extension methods: `PushPage`, `PopPage`, `InsertPageBefore`, `RemovePage`, `PopPagesToRoot`, `SetNewRootAndReset`



### BaseCommand, IBaseCommand
- Generic PCL ICommand implementation
- Supports generic command parameters