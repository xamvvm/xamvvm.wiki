## Boostrapping

Before you can use **xamvvm** it must be inialized by creating an instance of a concrete IBaseFactory class.

These concrete Factories classes are available
- **XamarinFormsPageFactory** for standard XamarinForms binding, the `BindingContext` proptery of the Page is set automatically to the PageModel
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
- You want to pass data to your Pagemodels or Pages construtor 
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

So if you don't want to use `automaticAssembliesDiscovery` you will have to do this for all Page/PageModel pairs. (you even can register PageModels/Pages at later time in the programm).

If you don't provide one or both of the funcs the object will be created using Reflection (again requires a paramerterless construtor otherwise you will get an exception) 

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
<sub>Given that `DataBaseService` is just an example class and the construtor of `DetailPageModel` will take a `DataBaseConnectionObject`.


Here the Page will be created automatically. Notice that the `createPageModel` will be lazily executed only when a Page of this type is used. Which also can help to reduce startup time *kick the can*


In the following example we want to pass the Page construtor a parameter like it's done for NavigationPage that need their base page passed in:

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

That we just can call this.GetPageFromCache is due to the fact that **xamvvm** includes [extension methods for the Application class](https://github.com/xamvvm/xamvvm/blob/master/source/Xamvvm.Forms/Extensions/ApplicationExtensions.cs) for convinience.


### Registering Container Pages

To make life a bit easier when dealing with container classes like `NavigationPage` or `TabbedPage` **xamvvm** offers special registration methods for this:

## TabbedPage



