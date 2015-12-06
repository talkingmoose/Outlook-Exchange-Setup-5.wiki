Basic server information includes the following properties. Adjust addresses, port numbers and other items as needed.

| Property      | Setting          | Description     |
| :------------ | :--------------- | :-------------- |
| `ExchangeServer`  | `exchange.example.com` | Address of your organization's Exchange server. |
| `ExchangeServerRequiresSSL `  | `true` | True for most servers. |
| `ExchangeServerSSLPort `  | `443` | If ExchangeServerRequiresSSL is true set the port to 443.<br />If ExchangeServerRequiresSSL is false set the port to 80.<br />Use a different port number only if your administrator instructs you. |