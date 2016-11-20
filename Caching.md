## General
All paged that are not created with one of the _xxCreateAsNewInstancexx_ methods are kept in memory. So do their PageModels as they are referenced from the Pages so the GC cannot collect them.
As a consequence the Constructor of a Page or PageModel will not be called when a Page is pushed from the Cache. Also bindings will not get updated unless the bound property on the PageModel is updated.

## Cache livetime
When creating your Factory you can define how many Pages should be kept in the cache at a the same time with the `maxPageCacheItems` parameter.
```C#
public XamarinFormsPageFactory(Application appInstance, 
                               int maxPageCacheItems = 6, 
                               bool automaticAssembliesDiscovery = true, 
                               params Assembly[] additionalPagesAssemblies)
```

When the number of Pages in the cache exceeds this number the Page which was used fewest will be removed from the cache and should no longer be used.

## Preventing caching of Pages

If you apply the  `[DisableCache]` Attribute to Pages or to PageModels this Pages won't be cached.

## Create Pages as new Instances

If you create/Push your Pages with one of the _xxCreateAsNewInstancexx_ Methods they won't get cached.


## Keeping more than one instance of the same Page in the cache
It might be necessary to use more than one instance of a Page in your App.
In this case you can provide a _cacheKey_ when creating/pushing pages.


## Removing Pages from the cache
To remove a single Page from the cache you can use

```C#
bool this.RemovePageTypeFromCache(string cacheKey = null) 
```
If you want to clear the whole cache you can use

```C#
this.ClearPageCache()
```
