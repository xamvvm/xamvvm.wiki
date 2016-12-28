Reactive Extensions and the ReactiveUI (RxUI) Framework are awesome tools in the belt of the knowing developer. Unfortunately especially its implementation for Xamarin Forms lacks good support for Navigation and Page creation, which was my main motivation to look for a lightweight framework to use together with RxUI. 

It turned out that **xamvvm** is ideal for this as it does not require your Pages or PageModels to derive from any base class so your ViewModel can always derive from `ReactiveObject`. 

## XamvvmFormsRxUIFactory

While `XamvvmFormsFactory` assigns the PageModel as BindingContext of its Page when creating them this does not really it RxUI as this expects the BindingContext in the Pages Property called `ViewModel`. To solve this we added another Factory named `XamvvmFormsRxUIFactory`. When using this your View/PageModels will be automatically assigned to the `ViewModel` Property of your page.

So initialization just look like this:

```C#
var factory = new XamvvmFormsRxUIFactory(this);
XamvvmCore.SetCurrentFactory(factory);

MainPage = this.GetPageFromCache<DemoListViewPageModel>() as Page;
```


To be able to use this your Pages have to be declared like:

```C#
public partial class MyPage : IBasePage<MyViewModel>, IViewFor<MyViewModel>
```

And your ViewModels like:

```C#
public class MyViewModel : ReactiveObject, IBasePageModel
```

And that's it.

With this navigation using `ReactiveCommands` can look like this:

```C#
NextPageCommmand = ReactiveCommand.CreateFromTask(() =>
                        this.PushPageFromCacheAsync<MainMenuTabPageModel>());
```



## Convinience Classes

If you are like me and don't like your class definitions cluttered with interfaces which are only for to make the framework work, you might like the following classes and interfaces that you can use instead.

>**Important: You do not have to use this classes and interfaces**

```C#
public interface IBasePageRxUI<TPageModel> 
    : IBasePage<TPageModel>, IViewFor<TPageModel> where TPageModel : BasePageModelRxUI
{
}
```

Your definition from above looks then like:

```C#
public partial class MyPage : IBasePageRxUI<MyViewModel>
```

The same goes for the ViewModel were we offer a BaseViewModel:

```C#
public class BasePageModelRxUI : ReactiveObject, IBasePageModel
{
}
```

Also we includes derived base classes for the most used Xamarin Forms page Types:


```C#
public class BaseContentPageRxUI<TPageModel> 
    : ReactiveContentPage<TPageModel>, IBasePageRxUI<TPageModel> where TPageModel : BasePageModelRxUI

public class BaseNavigationPageRxUI<TPageModel> 
    : ReactiveNavigationPage<TPageModel>, IBasePageRxUI<TPageModel> where TPageModel : BasePageModelRxUI

public class BaseTabbedPageRxUI<TPageModel> 
    : ReactiveTabbedPage<TPageModel>, IBasePageRxUI<TPageModel> where TPageModel : BasePageModelRxUI

public class BaseMasterDetailPageRxUI<TPageModel> 
    : ReactiveMasterDetailPage<TPageModel>,  IBasePageRxUI<TPageModel> where TPageModel : BasePageModelRxUI
```

By using them your Xaml definition would look like:

```C#
<xamvvm:BaseContentPageRxUI x:TypeArguments="MyProjectNamespace:MyPageModel" xmlns="http://xamarin.com/schemas/2014/forms" xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
        xmlns:xamvvm="clr-namespace:Xamvvm;assembly=Xamvvm.Forms.RxUI"
```

