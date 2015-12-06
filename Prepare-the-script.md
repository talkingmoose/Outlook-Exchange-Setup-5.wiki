This section guides you through configuring the Outlook Exchange Setup 5.0 files.

_Note: Be sure to preserve the Package folder's structure inside the Outlook Exchange Setup 5.0 folder you downloaded. It's designed to facilitate creating an Apple Installer package for deployment._

![Package folder hierarchy](https://raw.githubusercontent.com/wiki/talkingmoose/Outlook-Exchange-Setup-5.0/images/packagefolderhierarchy.png)

### Server, Preferences and Custom Message Properties

Locate the **Outlook Exchange Setup 5.0.scpt** AppleScript found in:  
`Outlook Exchange Setup 5.0 > Package > ROOT > Library > Talking Moose Industries > Scripts`

Double-click the AppleScript to open it in the **Script Editor** app found in:  
`Applications > Utilities`

The beginning of the script contains comments for the reader between a set of `(*` and `*)` markers. Everything between these markers is ignored when the script is executed.

Throughout the script are additional comments beginning with  `--` (double-hyphens or multiple hyphens). These are also comments and the script ignores them too.

The only section you need to customize is between:  
`--------------------------------------------`  
`-- Begin network, server and preferences`  
`--------------------------------------------`  

and  

`--------------------------------------------`  
`-- End network, server and preferences`  
`--------------------------------------------`

Each **property** in this section is a setting or preference the script uses when run. The property names reflect their purposes and include descriptions below each one. Most every property corresponds to an Exchange account setting in Outlook.

You'll find the **Accounts** pane under:  
`Outlook > Preferences`

#### Authentication

Outlook supports two types of user authentication with Exchange: **Kerberos** or **User Name and Password**. Choose the authentication method that works best in your environment.

Kerberos authenticated accounts use **Method:** _Kerberos_ with a Kerberos ID.

| Property      | Setting          | Description     |
| :------------ | :--------------- | :-------------- |
| `useKerberos` | `true`           | Set this to true only if Macs in your environment are bound to Active Directory and your network is properly configured. |

The script queries Active Directory for the Kerberos ID.

![Package folder hierarchy](https://raw.githubusercontent.com/wiki/talkingmoose/Outlook-Exchange-Setup-5.0/images/kerberosauthentication.png)

Standard authenticated accounts use **Method:** _User Name and Password_.

| Property      | Setting          | Description     |
| :------------ | :--------------- | :-------------- |
| `useKerberos` | `false`          | Set this to true only if Macs in your environment are bound to Active Directory and your network is properly configured. |

The script queries the Mac for the user name. Outlook prompts the user for a password when connecting to Exchange.

![Package folder hierarchy](https://raw.githubusercontent.com/wiki/talkingmoose/Outlook-Exchange-Setup-5.0/images/standardauthentication.png)

#### Exchange Server

Basic server information includes the following properties. Adjust addresses, port numbers and other items as needed.

| Property      | Setting          | Description     |
| :------------ | :--------------- | :-------------- |
| `ExchangeServer`  | `exchange.example.com` | Address of your organization's Exchange server. |
| `ExchangeServerRequiresSSL `  | `true` | True for most servers. |
| `ExchangeServerSSLPort `  | `443` | If ExchangeServerRequiresSSL is true set the port to 443.<br />If ExchangeServerRequiresSSL is false set the port to 80.<br />Use a different port number only if your administrator instructs you. |

#### Directory Server

Basic server information includes the following properties. Adjust addresses, port numbers and other items as needed.

| Property      | Setting          | Description     |
| :------------ | :--------------- | :-------------- |
| `DirectoryServer`  | `gc.example.com` | Address of an internal Global Catalog server<br />(a type of Windows domain controller).<br />The LDAP server in a Windows network will be a Global Catalog server,<br />which is separate from the Exchange Server. |
| `DirectoryServerRequiresAuthentication`  | `true` | True for most servers. |
| `DirectoryServerRequiresSSL`  | `true` | True for most servers. |
| `DirectoryServerSSLPort`  | `3269` | If DirectoryServerRequiresSSL is true set the port to 3269.<br />If DirectoryServerRequiresSSL is false set the port to 3268.<br />Use a different port number only if your Exchange administrator instructs you. |
| `DirectoryServerMaximumResults `  | `1000` | When searching the Global Catalog server<br />this number determines the maximum number of entries to display. |
| `DirectoryServerSearchBase`  |   | Example: `cn=users,dc=domain,dc=com`<br />Usually, this is empty. |

![Package folder hierarchy](https://raw.githubusercontent.com/wiki/talkingmoose/Outlook-Exchange-Setup-5.0/images/exchangeanddirectoryserversettings.png)