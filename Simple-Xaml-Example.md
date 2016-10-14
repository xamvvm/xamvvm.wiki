#Needs to be updated to new API

## Basic XAML example

![](http://res.cloudinary.com/dqeaiomo8/image/upload/c_scale,w_250/v1444343288/PageFactory/Examples/xaml_simple1.png) ![](http://res.cloudinary.com/dqeaiomo8/image/upload/c_scale,w_250/v1444343288/PageFactory/Examples/xaml_simple2.png)

#### App.cs:

```C#
public class App : Application
{
	public App()
	{
		MainPage = new XamarinFormsPageFactory().Init<SimpleXamlFirstViewModel, PFNavigationPage>();
	}	
}
```

#### SimpleXamlFirstPage.cs:

```C#
public partial class SimpleXamlFirstPage : PFContentPage<SimpleXamlFirstViewModel>
{
	public SimpleXamlFirstPage()
	{
		InitializeComponent();
	}
}
```

#### SimpleXamlFirstPage.xaml:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<pf:PFContentPage xmlns="http://xamarin.com/schemas/2014/forms" xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml" x:Class="PageFactory.Examples.Pages.SimpleXamlFirstPage"
	xmlns:pf="clr-namespace:DLToolkit.PageFactory"
    xmlns:local="clr-namespace:PageFactory.Examples"
    x:TypeArguments="local:ViewModels.SimpleXamlFirstViewModel"
    Title="SimpleXamlFirstPage">
	<ContentPage.Content>
		<Button Text="Open Second Page (and send message)" Command="{Binding OpenSecondPageCommand}"/>
	</ContentPage.Content>
</pf:PFContentPage>

```

#### SimpleXamlFirstViewModel.cs:

```C#
public class SimpleXamlFirstViewModel : BaseViewModel
{
	public SimpleXamlFirstViewModel()
	{
		OpenSecondPageCommand = new PageFactoryCommand(() => 
			PageFactory.GetMessagablePageFromCache<SimpleXamlSecondViewModel>()
			.SendMessageToViewModel("Hello", this, Guid.NewGuid())
			.PushPage());
	}

	public IPageFactoryCommand OpenSecondPageCommand { get; private set; }
}
```

#### SimpleXamlSecondPage.cs:

```C#
public partial class SimpleXamlSecondPage : PFContentPage<SimpleXamlSecondViewModel>
{
	public SimpleXamlSecondPage()
	{
		InitializeComponent();
	}
}
```

#### SimpleXamlSecondPage.xaml:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<pf:PFContentPage xmlns="http://xamarin.com/schemas/2014/forms" xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml" x:Class="PageFactory.Examples.Pages.SimpleXamlSecondPage"
	xmlns:pf="clr-namespace:DLToolkit.PageFactory"
    xmlns:local="clr-namespace:PageFactory.Examples"
    x:TypeArguments="local:ViewModels.SimpleXamlSecondViewModel">
	<ContentPage.Content>
		<Label Text="{Binding ReceivedMessage}" VerticalOptions="CenterAndExpand" XAlign="Center"/>
	</ContentPage.Content>
</pf:PFContentPage>

```

#### SimpleXamlSecondViewModel.cs:

```C#
public class SimpleXamlSecondViewModel : BaseViewModel
{
	public override void PageFactoryMessageReceived(string message, object sender, object arg)
	{
		ReceivedMessage = string.Format(
			"Received message: {0} with arg: {1} from: {2}",
			message, arg, sender.GetType());
	}

	public string ReceivedMessage {
		get { return GetField<string>(); }
		set { SetField(value); }
	}
}
```

Sources here: 
- [SimpleXamlFirstPage.xaml](https://github.com/daniel-luberda/DLToolkit.PageFactory/blob/master/Examples/Pages/SimpleXamlFirstPage.xaml)
- [SimpleXamlFirstPage.xaml.cs](https://github.com/daniel-luberda/DLToolkit.PageFactory/blob/master/Examples/Pages/SimpleXamlFirstPage.xaml.cs)
- [SimpleXamlFirstViewModel.cs](https://github.com/daniel-luberda/DLToolkit.PageFactory/blob/master/Examples/ViewModels/SimpleXamlFirstViewModel.cs)
- [SimpleXamlSecondPage.xaml](https://github.com/daniel-luberda/DLToolkit.PageFactory/blob/master/Examples/Pages/SimpleXamlSecondPage.xaml)
- [SimpleXamlSecondPage.xaml.cs](https://github.com/daniel-luberda/DLToolkit.PageFactory/blob/master/Examples/Pages/SimpleXamlSecondPage.xaml.cs)
- [SimpleXamlSecondViewModel.cs](https://github.com/daniel-luberda/DLToolkit.PageFactory/blob/master/Examples/ViewModels/SimpleXamlSecondViewModel.cs)