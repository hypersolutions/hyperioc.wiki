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
