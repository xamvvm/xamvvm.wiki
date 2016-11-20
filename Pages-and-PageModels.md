## PageModel convenience methods

All the following methods are extension methods based on IBasePageModel which is actually at the Moment just `INotifyPropertyChanged`

### Getting the current Page of a PageModel

```C#
var currentPage =  this.GetCurrentPage()
```

If you want to follow the MVVM model this methods should be taboo for you.

### Get a Page for a different PageModel


```C#
IBasePage<TPageModel> GetPageFromCache<TPageModel>(TPageModel pageModel = null,
                                                   string cacheKey = null)
```

if you provide a _pageModel_ object it will be assigned to the retrieved Page. If the Page is not in the cache a new instance will be created and added to the cache.

There is also an overload that accepts a _Type_ to define the PageModelType.

If you want a new not cached instance of a Page you can use `GetPageAsNewInstance`


## Page convenience methods

All the following methods are extension methods based on IBasePage and can be called from any code behind file of Pages that implement `IBasePage<>`


### Access the PageModel of a Page

```C#
TPageModel this.GetPageModel()
```

### Replace the PageModel of a Page

```C#
IBasePage<TPageModel> this.SetPageModel(TPageModel newPageModel);
```

### Execute an Action on the Page's PageModel

```C#
this.ExecuteOnPageModel(Action<TPageModel> action);
```

### Page creation methods

There are Page creation extensions on Page level, but following MVVM philosophy you should forget that I have told you. 




