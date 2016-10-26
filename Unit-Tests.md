**xamvvm** supports unit testing of pagemodel based navigation by providing an `XamvvmMockFactory` which behaves likle the real factories but without pushing or popping any real pages. 

To check if PageModel based operations were sucessfull `XamvvmMockFactory` offers the following static properties:

* **LastActionSuccess** will tell you if a navigation method was sucessfull and not intercepted
* **XammvvmAction** tells you the last action that was executed
* **TargetPageModel** gives you the  PageModel that was Pushed/Popped

Here is an example using _xunit_:



```C#
namespace ExampleUnitTests.Droid
{
    public class ViewModelUnitTest
    {

        public ViewModelUnitTest()
        {
            var factory = new XamvvmMockFactory();
            XamvvmCore.SetCurrentFactory(factory);
        }

        [Fact]
        public void DetailButtonCommand()
        {

            var mainPageModel = new MainPageModel();

            mainPageModel.DetailButtonCommand.Execute("red");

            Assert.True(XamvvmMockFactory.LastActionSuccess);
            Assert.Equal(XamvvmMockFactory.XammvvmAction.PagePushed, XamvvmMockFactory.LastAction);
            Assert.IsType<DetailPageModel>(XamvvmMockFactory.TargetPageModel);
            Assert.Equal("red", ((DetailPageModel) XamvvmMockFactory.TargetPageModel).Text);


        }
    }
}
```
