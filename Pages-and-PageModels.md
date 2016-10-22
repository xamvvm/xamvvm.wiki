## PageModel convenience methods

All the follwing methods are extension methods based on IBasePageModel which is actually at the Moment just `INotifyPropertyChanged`

### Getting the current Page of a PageModel

```
var currentPage =  this.GetCurrentPage()
```

If you want to follow the MVVM model this methods should be taboo for you.

### Get a Page for a different PageModel


```
IBasePage<TPageModel> GetPageFromCache<TPageModel>(TPageModel pageModel = null,
                                                   string cacheKey = null)
```

if you provide a _pageModel_ object it will be assigned to the retrieved Page. If the Page is not in the cache a new instance will be created and added to the cache.

There is also an overload that accepts a _Type_ to define the PageModelType.

If you want a new not cached instance of a Page you can use `GetPageAsNewInstance`


## Page convenience methods

All the following methods are extension methods based on IBasePage and can be called from any code behind file of Pages that Implement `IBasePage<>`


### Access the PageModel of a Page




