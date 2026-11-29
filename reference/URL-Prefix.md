You can have multiple BELA instances using the same host address, each identified by a different URL prefix.

Examples:
```
https://bela.mycompany.com/customers
https://bela.mycompany.com/billing
https://bela.mycompany.com/operations
```

## 1. Set the url.prefix Property

Add a line to the [bela.properties](bela.properties.md) file of each BELA instance with a different URL prefix, for example:
```
url.prefix=customers
```
Now BELA will accept requests in this format:
```
https://{your-bela-host}/customers/...
```

## 2. Configure Your Proxy

Configure your reverse proxy to route requests to each BELA instance according to its URL prefix.


## 3. Single Sign-On (SSO)

Create an app in your SSO for each BELA instance, with this redirect URI:
```
https://{your-bela-host}/{your-url-prefix}/callback
```
Example:
```
https://{your-bela-host}/customers/callback
```
