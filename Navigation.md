**xamvvm** encourages<sup>*</sup> PageModel driven Navigation. Which means Pages shouldn't know anything about the App's workflow. All Pushing and Popping of pages is done by the ViewModel.

<sub>* You could almost say enforces. But if you would not want to use PageModel first navigation you are wrong here ;-) </sub>

In almost all cases you will just use the PageModel extension functions that you can call on all PageModels that implement `INotifyPropertyChanged`.

Here are the available navigation extension methods. I present them how they 
will be used, not as full header definition for easier readability:

<sub>I also omit the generic parameters as you don't need to specify them in the most cases.</sub>


### Pushing Pages 


```C#
/// <summary>
/// Pushes the page into current navigation stack.
/// </summary>
/// <returns>sucess as bool</returns>
/// <param name="currentPageModel">Current page model.</param>
/// <param name="pageToPush">Page to push.</param>
/// <param name="executeOnPageModel">Execute on page model.</param>
/// <param name="animated">If set to <c>true</c> pushing is animated.</param>
Task<bool> PushPageAsync(this TCurrentPageModel currentPageModel,
                         IBasePage<TPageModel> pageToPush, 
                         Action<TPageModel> executeOnPageModel = null,
                         bool animated = true) 
```

If you just want to push the page that's what you have to do.

```C#
/// Pushes a page onto current navigation stack.
bool wasSuccessFullPushed = await this.PushPageAsync(pageToPush);
```


If you want to modify the PageModel before the Page is displayed you can provide an `Action<YourPageModelType>` that is executed on the pushed page's PageModel.
This can be used to pass data from on PageModel to the other when pushing a Page.

```C#
var string DataForDetailPage = "Some Data";

bool wasSuccessFullPushed = await this.PushPageAsync(DetailPage,
                                        (pm) => pm.SetData(DataForDetailPage));
```

This would call the method `SetData` of the DetailPageModel and pass the local variable `DataForDetailPage`. 

The above method expects a Page object to push, that you will normally acquire by calling `this.GetPageFromCache()` or `this.GetPageAsNewInstance()` which gives you finer control on page creation. See [Pages And PageModels](Pages-And-PageModels) for details.


**In most cases you just want to define the PageModel  that should be pushed:**


```C#
/// <summary>
/// Pushes a cached page based on a given ViewModelType into current navigation stack. If the Page is not in the cache a new instance is created
/// </summary>
/// <returns>sucess as bool</returns>
/// <param name="currentPageModel">Current page model.</param>
/// <param name="executeOnPageModel">Execute on page model.</param>
/// <param name="cacheKey">Cache key. See </param>
/// <param name="animated">If set to <c>true</c> animated.</param>
/// <typeparam name="TPageModel">Type of the PageModel that should be pushed</typeparam>
Task<bool> PushPageFromCacheAsync<TPageModel>(this IBasePageModel currentPageModel,
                                              Action<TPageModel> executeOnPageModel = null, 
                                              string cacheKey = null, 
                                              bool animated = true) 
```
<sub>For explanation of the *Cache Key* look at [Caching](Caching)</sub>


So in the most simple form it looks like:

```C#
bool success = await PushPageFromCacheAsync<PageModelTypeToPush>();
```

This method as an optional `Action<PageModelTypeTpPush>` parameter too.

When using this your PageModel will have no reference to your PageTypes at all.


For pushing modal Pages two Methods with the same parameters `PushModalPageAsync` and `PushModalPageFromCacheAsync`


### Popping Pages

Popping pages is straight forward:

```C#
/// <summary>
/// Pops the page from current navigation stack.
Task<bool> PopPageAsync<TPageModel>(this TPageModel pageModel, bool animated = true)
```

```C#
// Most simple example
await this.PopPageAsync();
```

If you have pushed the Page with`PushModalPageAsync` and `PushModalPageFromCacheAsync` you have to use the coresponding `PopModalPageAsync()` 

**Popping a page will not remove it from cache which means the linked ViewModel will stay in Memory too.**

### Manipulating the Navigation Stack

Sometimes it may be necessary to remove a Page that's somewhere down the stack from the NavigationStack so that when  popping this page will no longer displayed. This can be achieved by using  `RemovePageAsync()


```C#
/// <summary>
/// Removes the page from current navigation stack.
/// </summary>
/// <returns>success as bool</returns>
/// <param name="currentPageModel">Current page model.</param>
/// <param name="pageModelAndPageToRemove">Page to remove referenced by it's PageModel.</param>
/// <typeparam name="TCurrentPageModel">The 1st type parameter.</typeparam>
/// <typeparam name="TPageModel">The 2nd type parameter.</typeparam>
public static Task<bool> RemovePageAsync<TCurrentPageModel, TPageModel>(this TCurrentPageModel currentPageModel, 
                                                                        TPageMode> pageModelAndPageToRemove)
```


To insert a Page at any place inside the NavigationStack you can use `InsertPageBeforeAsync`

```
/// <summary>
/// Inserts  a page before another one in the current navigation stack.
/// </summary>
/// <returns>sucess as bool</returns>
/// <param name="pageToInsert">Page that will get inserted.</param>
/// <param name="beforePage"> defines the place where in the stack ( before 'beforePage' ) it will be inserted.</param>
/// <typeparam name="TCurrentPageModel">The 1st type parameter.</typeparam>
/// <typeparam name="TPageModel">The 2nd type parameter.</typeparam>
Task<bool> InsertPageBeforeAsync<TPageModel, TBeforePageModel>(IBasePage<TPageModel> pageToInsert, IBasePage<TBeforePageModel> beforePage) where TPageModel : class, 
                                                               IBasePageModel where TBeforePageModel : class, IBasePageModel
```

If you want to cleanup the whole NavigationStack you can use `PopPagesToRootAsync()`

```C#
/// <summary>
/// Pops all pages to root in current navigation stack.
/// </summary>
/// <returns>The pages to root async.</returns>
/// <param name="currentPageModel">Current page model.</param>
/// <param name="clearCache">If set to <c>true</c> clear cache.</param>
/// <param name="animated">If set to <c>true</c> animated.</param>
/// <typeparam name="TCurrentPageModel">The 1st type parameter.</typeparam>
public static Task<bool> PopPagesToRootAsync<TCurrentPageModel>(this TCurrentPageModel currentPageModel, bool clearCache = false, bool animated = true)  where TCurrentPageModel : class, IBasePageModel
```

Sometimes it makes much more sense just to replace the current _MainPage_ instead of building up a navigation stack e.g. Login pages. For this **xamvvm** offers `SetNewRootAndResetAsync`

```
	    /// <summary>
	    /// Sets the new root and resets based on PageModel
	    /// </summary>
	    /// <returns>The new root and reset async.</returns>
	    /// <param name="clearCache">If set to <c>true</c> clear cache.</param>
	    /// <typeparam name="TPageModelOfNewRoot">The 1nd type parameter.</typeparam>
	    Task<bool> SetNewRootAndResetAsync<TPageModelOfNewRoot>(bool clearCache = true)
	        where TPageModelOfNewRoot : class, IBasePageModel;
```


This also exists as extension method to IBaseViewModel, so you can call it like

```
this.SetNewRootAndReset<NewRootPageModelType>()
```

There is also an overload that works on Page types instead on PageModelTypes but we recommend working always on PageModels.  


### Navigation interception

If your PageModel or your Page implements one or more of the following Interfaces it will be notified when navigation events happen:


```C#
	/// If you want to implement all navigation events just use this Interface 
    public interface INavigationInterceptors : INavigationRemovingFromCache, INavigationCanPush, INavigationPushed, 
        INavigationCanPop, INavigationPopped, INavigationCanInsert, INavigationInserted, INavigationCanRemove, INavigationRemoved
	{
	}

    public interface INavigationRemovingFromCache
    {
        /// Triggered when page is removed from cache.
        void NavigationRemovingFromCache();
    }

    public interface INavigationCanPush
    {
        /// Triggered when pushing. If <c>false</c>returned push is cancelled.
        bool NavigationCanPush();
    }

    public interface INavigationPushed
    {
        /// Triggered when pushed.
        void NavigationPushed();
    }

    /// INavigationPopping.
    public interface INavigationCanPop
    {
        /// Triggered when popping. If <c>false</c>returned pop is cancelled.
        bool NavigationCanPop();
    }

    /// INavigationPopped.
    public interface INavigationPopped
    {
        /// Triggered when popped.
        void NavigationPopped();
    }

    public interface INavigationCanInsert
    {
        /// Triggered when inserting. If <c>false</c>returned insert is cancelled.
        bool NavigationCanInsert();
    }

    public interface INavigationInserted
    {
        /// Triggered when inserted.
        void NavigationInserted();
    }


    public interface INavigationCanRemove
    {
        /// Triggered when removing. If <c>false</c>returned remove is cancelled.
        bool NavigationCanRemove();
    }

    /// INavigationRemoved.
    public interface INavigationRemoved
    {
        /// Triggered when removed.
        void NavigationRemoved();
    }
}
```






#### Example:

```C#
public void NavigationPopped()
{
	// Removes Page instance from PageFactory cache (it will be no longer needed)
	this.RemovePageInstanceFromCache();
}
```

```C#
public  bool NavigationPushing()
{
	// Page cannot be pushed if SomeCheckIsValid condition isn't met!!!
	if (!SomeCheckIsValid)
		return false;

	return true;
}
```
