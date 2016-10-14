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
