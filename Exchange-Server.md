Basic server information includes the following properties. Adjust addresses, port numbers and other items as needed.

| Property      | Setting          | Description     |
| :------------ | :--------------- | :-------------- |
| `ExchangeServer`  | `exchange.example.com` | Address of your organization's Exchange server.<br /><br />Office 365 customers should use `outlook.office365.com`. |
| `ExchangeServerRequiresSSL `  | `true` | True for most servers.<br /><br />Office 365 customers should use `true`. |
| `ExchangeServerSSLPort `  | `443` | If ExchangeServerRequiresSSL is true set the port to 443.<br /><br />If ExchangeServerRequiresSSL is false set the port to 80.<br /><br />Use a different port number only if your administrator instructs you.<br /><br />Office 365 customers should use `443`. |