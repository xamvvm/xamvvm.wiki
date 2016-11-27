**xamvvm** includes its own `ICommand` implementation `BaseCommand` this comes in two flavors, one not typed and one strongly typed.
It can be used as direct replacement of the Xamarin Forms `Command` type.

Using `BaseCommand`has the following advantages:

- No reference from your PageModels to Xamarin Forms, meaning easier to unit test
- Returns `CanExecute` as false until the action / task specified for BaseCommand is completed, meaning that e.g. bound Buttons stay disabled so that they cannot selected multiple times.
- Command parameters can be strongly typed


See [BaseCommand.cs](https://github.com/xamvvm/xamvvm/blob/master/source/Xamvvm.Core/Implementations/BaseCommand.cs) for Details.