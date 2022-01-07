To use this library in a asp dotnet app you can install [ZarinpalSharp.Asp](https://www.nuget.org/packages/ZarinpalSharp.Asp/) from nuget.

This is simple extension package and you don't really need that. just take a look at [AspExtensions.cs](https://github.com/immmdreza/ZarinpalSharp/blob/master/ZarinSharp.Asp/AspExtensions.cs) so you can see!

## How to?
- [Full Example](https://github.com/immmdreza/ZarinpalSharp/tree/master/Examples/WebApplication)

After installation you should add `ZarinClient` to `IServicesCollection` in `Startup.cs` file, like below:

1. Add reference to [ZarinpalSharp.Asp](https://www.nuget.org/packages/ZarinpalSharp.Asp/).
```cs
using ZarinSharp.Asp;
```
2. Add `ZarinClient` with configurations.
```cs
// Add Zarinpal client with Configurations specified in appsettings.json
services.AddZarinClient(Configuration.GetZarinpalConfiguration());
```
3. Add configurations to `appsettings.json`
- (_`GetZarinpalConfiguration()` Reads configs from `appsettings.json`_)
```json
"ZarinpalConfiguration": {
    "Token": "1344b5d4-0048-11e8-94db-005056a205be",
    "CallbackUrl": "http://yoursite.com/verify"
}
```
4. Use client in your **Controller** or anywhere else using DI.
```cs
// Get ZarinClient from services collection via DI.
private readonly IZarinClient _zarinClient;

public PaymentController(IZarinClient zarinClient)
{
    _zarinClient = zarinClient;
}

#region Request Payment
[HttpGet]
public async Task<ZarinpalPaymentRequestRespond> GetAsync()
{
    // Request a payment.
    return await _zarinClient.PaymentRequestAsync(20000, "This is my payment!");
}
#endregion
```
