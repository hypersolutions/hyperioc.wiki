## The Factory get

Instances are resolved via the _Factory_ class **Get** method:
```
var service = factory.Get<IAccountService>();
```

You can also get a specific instance if you have specified a key during construction:
```
var service = factory.Get<IAccountService>("KEY");
```
## Self registration

To aid factory support throughout your code, the _IFactoryResolver_ interface is automatically registered. Basically it's a bad idea to have references of the _IoC_ throughout your codebase. Typically the entry project will be the place where your _IoC_ is referenced and built, thus allowing easy switching of the _IoC_ or to control the construction in one place.

Typically for a factory, you would define your factory interface in a shared location in your codebase but implement it in your entry project where you have the _IoC_ reference:
```
var factory = new Factory();
factory.Add<IAccountService, AccountService>("Main");
factory.Add<IAccountService, OtherAccountService>("Other");
factory.Add<IAccountServiceFactory, AccountServiceFactory>();

var serviceFactory = factory.Get<IAccountServiceFactory>();
var service = serviceFactory.Create("Other");
```
Where the _IAccountServiceFactory_ implementation looks like:
```
public class AccountServiceFactory : IAccountServiceFactory
{
    private readonly IFactoryResolver _resolver;

    public AccountServiceFactory(IFactoryResolver resolver)
    {
        _resolver = resolver;
    }

    public IAccountService Create(string key)
    {
        return _resolver.Get<IAccountService>(key);
    }
}
```