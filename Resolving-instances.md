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

To aid factory style resolution throughout your code, the _IFactoryResolver_ interface.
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