After the redirection the user, you can verify the payment that user made.

If it's a web application, Zarinpal will redirect user to your callback url (Specified in [ZarinClient](ZarinClient)). Here you made your verification (Or you may choose some other ways).

## How to?
```cs
try
{
    var verify = await _zarinClient.VerifyPaymentAsync(20000, authority);
}
catch (ZarinpalException e)
{
    // handle
}
```

### Note
If verify was unsuccessful the Error will raise! Code 100 ( Successfully verified ) and Code 101 ( Already verified ) are both considered as success.
