#Needs to be updated to new API



## Basic C# only example

#### Initialization
```C#
public App()
{
	var pageFactory = new XamarinFormsPageFactory();
	var navigationPage = pageFactory.Init<SimpleFirstViewModel, PFNavigationPage>();
	MainPage = navigationPage;
}
```

#### SimpleFirstViewModel.cs:
```C#
public class SimpleFirstViewModel : BaseViewModel
{
	public SimpleFirstViewModel()
	{
		PageTitle = "HomePage";
		LabelText = "This is first Page";

		OpenPageCommand = new PageFactoryCommand(() => {

			PageFactory.GetMessagablePageFromCache<SimpleSecondViewModel>()
				.ResetViewModel()
				.SendMessageToViewModel("ViewModelTestMessage", sender: this, arg: Guid.NewGuid())
				.SendMessageToPage("PageTestMessage", sender: this, arg: Guid.NewGuid())
				.PushPage();
		}); 
	}

	public IPageFactoryCommand OpenPageCommand { get; private set; }

	public string LabelText
	{
		get { return GetField<string>(); }
		set { SetField(value); }
	}

	public string PageTitle
	{
		get { return GetField<string>(); }
		set { SetField(value); }
	}
}
```
***`BaseViewModel` inheritance is optional - `PF.Factory` static class methods could be used instead.***

#### SimpleFirstPage.cs:
```C#
public class SimpleFirstPage : PFContentPage<SimpleFirstViewModel>
{
	public SimpleFirstPage()
	{
		this.SetBinding<SimpleFirstViewModel>(Page.TitleProperty, v => v.PageTitle);

		var button = new Button() {
			HorizontalOptions = LayoutOptions.FillAndExpand,
			VerticalOptions = LayoutOptions.FillAndExpand,
			Text = "Open Second Page"
		};
		button.SetBinding<SimpleFirstViewModel>(Button.CommandProperty, v => v.OpenPageCommand);

		Content = button;
	}
}
```

#### SimpleSecondViewModel.cs:
```C#
public class SimpleSecondViewModel : BaseViewModel
{
	public SimpleSecondViewModel()
	{
		PageTitle = "SecondPage";

		PopPageCommand = new PageFactoryCommand(() => {
			this.GetPage()
				.PopPage();
		}); 
	}

	public override void PageFactoryMessageReceived(string message, object sender, object arg)
	{
		System.Diagnostics.Debug.WriteLine("SimpleSecondViewModel received {0} message from {1} with arg: {2}",  
			message, sender.GetType(), arg);
	}   

	public IPageFactoryCommand PopPageCommand { get; private set; }

	public string PageTitle
	{
		get { return GetField<string>(); }
		set { SetField(value); }
	}
}
```

#### SimpleSecondPage.cs:
```C#
public class SimpleSecondPage : PFContentPage<SimpleSecondViewModel>
{
	public SimpleSecondPage()
	{
		this.SetBinding<SimpleSecondViewModel>(Page.TitleProperty, v => v.PageTitle);

		var button = new Button() {
			HorizontalOptions = LayoutOptions.FillAndExpand,
			Text = "Pop page"
		};
		button.SetBinding<SimpleSecondViewModel>(Button.CommandProperty, v => v.PopPageCommand);

		Content = button;
	}

	public override void PageFactoryMessageReceived(string message, object sender, object arg)
	{
		System.Diagnostics.Debug.WriteLine("SimpleSecondPage received {0} message from {1} with arg: {2}",  
			message, sender.GetType(), arg);
	}

	public override bool PageFactoryPushing()
	{
		System.Diagnostics.Debug.WriteLine("SimpleSecondPage PageFactoryPushing");

		return base.PageFactoryPushing();
	}

	public override void PageFactoryPushed()
	{
		System.Diagnostics.Debug.WriteLine("SimpleSecondPage PageFactoryPushed");
	}

	public override bool PageFactoryPopping()
	{
		System.Diagnostics.Debug.WriteLine("SimpleSecondPage PageFactoryPopping");

		return base.PageFactoryPopping();
	}

	public override void PageFactoryPopped()
	{
		System.Diagnostics.Debug.WriteLine("SimpleSecondPage PageFactoryPopped");
	}

	public override void PageFactoryRemovingFromCache()
	{
		// FREE some resources here

		base.PageFactoryRemovingFromCache();
	}
}
```

Sources: 

- [SimpleFirstPage.cs](https://github.com/daniel-luberda/DLToolkit.PageFactory/blob/master/Examples/Pages/SimpleFirstPage.cs)
- [SimpleFirstViewModel.cs](https://github.com/daniel-luberda/DLToolkit.PageFactory/blob/master/Examples/ViewModels/SimpleFirstViewModel.cs)
- [SimpleSecondPage.cs](https://github.com/daniel-luberda/DLToolkit.PageFactory/blob/master/Examples/Pages/SimpleSecondPage.cs)
- [SimpleSecondViewModel.cs](https://github.com/daniel-luberda/DLToolkit.PageFactory/blob/master/Examples/ViewModels/SimpleSecondViewModel.cs)