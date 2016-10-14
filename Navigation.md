**xamvvm** encourages<sup>*</sup> PageModel driven Navigation. Which means Pages shouln't now anything about the App's workflow. All Pushing and Popping of pages is done by the ViewModel.

Is almost all cases you will just use the PageModel extension functions that


#Under constrution more soon



<sub>* You could almost say enforces. BUt if you would not want to use PageModel first navigation you are wrong here ;-) </sub>

#### Navigation interception

#### Example:


```C#
public void PageFactoryPopped()
{
	// Removes Page instance from PageFactory cache (it will be no longer needed)
	this.RemovePageInstanceFromCache();
}
```

```C#
public  bool PageFactoryPushing()
{
	// Page cannot be pushed if SomeCheckIsValid condition isn't met!!!
	if (!SomeCheckIsValid)
		return false;

	return true;
}
```
