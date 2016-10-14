#### Navigation interception

You can intercept navigation. For that your Pages have to implement one or all of the available INavivation interfaces.

```C#

// If you want to implementall ;-)
public interface INavigationInterceptors : INavigationRemovingFromCache, INavigationPushing, INavigationPushed, 
	INavigationPopping, INavigationPopped, INavigationInserting, INavigationInserted, INavigationRemoving, INavigationRemoved {}

public interface INavigationRemovingFromCache
{
	/// Triggered when removing from cache.
	void PageFactoryRemovingFromCache();
}

public interface INavigationPushing
{
	/// Triggered when pushing. If <c>false</c>returned push is cancelled.
	bool PageFactoryPushing();
}

public interface INavigationPushed
{
	/// Triggered when pushed.
	void PageFactoryPushed();
}

public interface INavigationPopping
{
	/// Triggered when popping. If <c>false</c>returned pop is cancelled.
	bool PageFactoryPopping();
}

public interface INavigationPopped
{
	/// Triggered when popped.
	void PageFactoryPopped();
}

public interface INavigationInserting
{
	/// Triggered when inserting. If <c>false</c>returned insert is cancelled.
	bool PageFactoryInserting();
}

public interface INavigationInserted
{
	/// Triggered when inserted.
	void PageFactoryInserted();
}

public interface INavigationRemoving
{
	/// Triggered when removing. If <c>false</c>returned remove is cancelled.
	bool PageFactoryRemoving();
}

public interface INavigationRemoved
{
	/// Triggered when removed.
	void PageFactoryRemoved();
}
```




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
