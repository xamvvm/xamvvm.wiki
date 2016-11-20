## Bootstrapping

Before you can use **xamvvm** it must be initialized by creating an instance of a concrete IBaseFactory class.

These concrete Factories classes are available
- **XamarinFormsPageFactory** for standard XamarinForms binding, the `BindingContext` property of the Page is set automatically to the PageModel
- **RxUIXamarinFormsPageFactory** for using *ReactiveUI* type bindings. the `ViewModel` property of the Page is set automatically to the PageModel

Both offer constructors with the same parameters

```C#
public XamarinFormsPageFactory(Application appInstance, 
                               int maxPageCacheItems = 6, 
                               bool automaticAssembliesDiscovery = true, 
                               params Assembly[] additionalPagesAssemblies)
```

- `appInstance`: a reference to your `Application` object. Just pass `this` when creating the factory from your Apps construtor
- `maxPageCacheItems`: maximum number of pages that should be kept cached at a time. If the number of Pages exceeds this limit the page that was least used will be removed from the cache.
- `automaticAssembliesDiscovery` : if true **xamvvm** will try to find all Page and according Pagemodels automatically at startup and register them.
- `additionalPagesAssemblies` : if you have PageModels defined in other assemblies than the current one, you can pass them here and they will be scanned for PageModels and Pages too.


After constructing your PageFactory you have to set it as CurrentFactory so that **xamvvm** knows to use it from now on.

```C#
XamvvmCore.SetCurrentFactory(factory);
```

Which means also you could have more than one factory with different Pages/PageModels registered and you could swap them if you want.

If you need to access the current PageFactory at a later time (which should be rarely necessary) you can do this by the static property `XamvvmCore.Current`.


### Registering PageModels manually

Besides the automatic discovery and registration you can also register Pages/PageModels manually which can make sense when:

- StartUpTime is critical and scanning the assembly would take too much time
- You want to pass data to your Pagemodels or Pages constructor 
- You want to register different Pages to PageModels at runtime e.g. based on the screen size (phone/tablet)


If you want to register a Page/PageModel manually you have to pass two creation funcs which can pass data due to Lambda closure.

```C#
public virtual void RegisterView<TPageModel, TPage>(Func<IBasePageModel> createPageModel = null,
                                                    Func<object> createPage = null) where TPageModel : class, IBasePageModel where TPage : class
```

#### A most basic example that does just manual registration

```C#
factory.RegisterView<DetailPageModel, DetailPage>(
            createPageModel: () =>
            {
                return   new DetailPageModel();
            },
            createPage: () =>
            {
                return new DetailPage();
            });
```

So if you don't want to use `automaticAssembliesDiscovery` you will have to do this for all Page/PageModel pairs. (you even can register PageModels/Pages at later time in the program).

If you don't provide one or both of the funcs the object will be created using Reflection (again requires a paramerterless constructor otherwise you will get an exception) 

So this would be the same as above. Only registration (linking PageModel type to Page), creation via Reflection. No `automaticAssembliesDiscovery` necessary 

```C#
factory.RegisterView<DetailPageModel, DetailPage>();
```


#### Passing parameters

Now an example that take more advantages of the funcs

```C#
string databaseConnectionString = "MyDataBaseConnectionString

factory.RegisterView<DetailPageModel, DetailPage>(
            createPageModel: () =>
            {
                var dbConnection = DataBaseService.OpenConnection(MyDataBaseConnectionString)
                return   new DetailPageModel(dbConnection);
            });
```
<sub>Given that `DataBaseService` is just an example class and the constructor of `DetailPageModel` will take a `DataBaseConnectionObject`.


Here the Page will be created automatically. Notice that the `createPageModel` will be lazily executed only when a Page of this type is used. Which also can help to reduce startup time *kick the can*


In the following example we want to pass the Page constructor a parameter like it's done for NavigationPage that need their base page passed in:

```C#
var factory = new XamarinFormsPageFactory(this);

// Register custom navigation (using non default constructor)
factory.RegisterView<MainNavigationPageModel, MainNavigationPage>(
    createPage: () =>
    {
        var mainPage = this.GetPageFromCache<MainPageModel>();
        var navPage = new MainNavigationPage(mainPage as Page);
        return navPage ;
    });

XamvvmCore.SetCurrentFactory(factory);

MainPage = this.GetPageFromCache<MainNavigationPageModel>() as NavigationPage;
```

Here `MainPageModel` and `MainPage` have been registered automatically by assemly scan as the default value for `automaticAssembliesDiscovery` is `true`.

That we just can call this.GetPageFromCache is due to the fact that **xamvvm** includes [extension methods for the Application class](https://github.com/xamvvm/xamvvm/blob/master/source/Xamvvm.Forms/Extensions/ApplicationExtensions.cs) for convenience.


### Registering Container Pages

To make life a bit easier when dealing with container classes like `NavigationPage` or `TabbedPage` **xamvvm** offers special registration methods for this:

#### NavigationPage

For most use case you will use this version of `RegisterNavigationPage`

```
void RegisterNavigationPage<TNavPageModel, TInitalPageModel>() 	where TNavPageModel : class, IBasePageModel 
															    where TInitalPageModel : class, IBasePageModel
```

like `factory.RegisterNavigationPage<MyNavigationPageModelType, MyFirstPageModelType>()`. When you later call `GetPageFromCache<MyNavigationPageModelType>()` it will give you an instance of your `MyNavigationPage` including an instance of `MyFirstPageModelType` as the first Page in the navigation stack.


#### TabbedPage

For most use case you will use this version of `RegisterTabbedPage` where you pass a list of PageModel types

```
public virtual void RegisterTabbedPage<TTabbedPageModel>(IEnumerable<Type> subPageModelTypes) where TTabbedPageModel : class, IBasePageModel
```

like 
```
factory.RegisterTabbedPage<MyTabbedPageModelType>( new Type[] 
    {
        typeof(TabPageModel_1), 
        typeof(TabPageModel_2), 
        typeof(TabPageModel_3), 
    })
```


When you later call `GetPageFromCache<MyTabbedPageModelType>()` it will give you an instance of your `MyTabbedPage` including instances for all tabs.


#### If you need more Control over ContainerPage registration

**xamvvm** also offers this methods which take creation functions that will be used to instantiate the Pages and PageModels

```
void RegisterNavigationPage<TNavPageModel>(Func<IBasePage<IBasePageModel>> initialPage = null, 
                                           Func<TNavPageModel> createNavModel = null, 
                                           Func<IBasePage<IBasePageModel>, IBasePage<TNavPageModel>> createNav = null) where TNavPageModel : class, IBasePageModel
```

if you have leave `initialPage = null` it will register an empty `NavigationPage` if you don't provide one of the other creation functions it will try to instantiate the Page and PageModel based on previous autodiscovery or registration.

```
void RegisterTabbedPage<TTabbedPageModel>(Func<IEnumerable<IBasePage<IBasePageModel>>> createSubPages, 
                                          Func<TTabbedPageModel> createTabModel = null, 
                                          Func<IEnumerable<IBasePage<IBasePageModel>>, IBasePage<TTabbedPageModel>> createTabPage = null) where TTabbedPageModel : class, IBasePageModel
```

In contrast to the simple variant above the creation func createSubPages has to return an array of Pages not PageModels.




