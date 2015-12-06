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

![Exchange account using Kerberos authentication](https://raw.githubusercontent.com/wiki/talkingmoose/Outlook-Exchange-Setup-5.0/images/kerberosauthentication.png)

Standard authenticated accounts use **Method:** _User Name and Password_.

| Property      | Setting          | Description     |
| :------------ | :--------------- | :-------------- |
| `useKerberos` | `false`          | Set this to true only if Macs in your environment are bound to Active Directory and your network is properly configured. |

The script queries the Mac for the user name. Outlook prompts the user for a password when connecting to Exchange.

![Exchange account using standard authentication](https://raw.githubusercontent.com/wiki/talkingmoose/Outlook-Exchange-Setup-5.0/images/standardauthentication.png)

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
| `DirectoryServerMaximumResults `  | `1000` | When searching the Global Catalog server this number determines the maximum number of entries to display. |
| `DirectoryServerSearchBase`  |   | Example: `cn=users,dc=domain,dc=com`<br />Usually, this is empty. |

![Exchange and Directory server settings](https://raw.githubusercontent.com/wiki/talkingmoose/Outlook-Exchange-Setup-5.0/images/exchangeanddirectoryserversettings.png)

#### For Active Directory users

Outlook Exchange Setup 5.0 works best when run on Macs bound to Active Directory. It can retrieve all user information from a user's AD account. Therefore, it has only one property to set.

| Property      | Setting          | Description     |
| :------------ | :--------------- | :-------------- |
| `getUserInformationFromActiveDirectory`  | `true` | If Macs are bound to Active Directory they can probably use dscl to return the current user's email address, phone number, title, etc. Use Active Directory when possible, otherwise complete the next section. |

#### For non Active Directory users

Without Active Directory, Outlook Exchange Setup 5.0 must rely on information it can gather from the current OS X user account. It must correctly concatenate parts of that information to make a best effort guess to determine the user's email address.

| Property      | Setting          | Description     |
| :------------ | :--------------- | :-------------- |
| `domainName`  | `example.com` | Complete this only if not using Active Directory to get user information. The part of your organization's email address following the @ symbol. |
| `emailFormat`  | `1` | When Active Directory is unavailable to determine a user's Email address, this script will attempt to parse it from the display name of the user's login.<br />Describe your organization's email format:<br />1: Email format is first.last<nolink>@domain.com<br />2: Email format is first<nolink>@domain.com<br />3: Email format is flast<nolink>@domain.com (first name initial plus last name)<br />4: Email format is shortName<nolink>@domain.com |
| `displayName`  | `2` | Describe how the user's display name appears at the bottom of the menu when clicking the Apple menu (Log Out Joe Cool... or Log Out Cool, Joe...).<br />1: Display name appears as "Last, First"<br />2: Display name appears as "First Last" |
| `domainPrefix`  |  | Optionally append a NetBIOS domain name to the beginning of the user's short name. Be sure to use two backslashes when adding a name.<br />Example: Use "TALKINGMOOSE\\\" to set user name "TALKINGMOOSE\username" |

#### User Experience

By default, the script requires no user interaction. However, if users need to specify a different email server from the standard server or they need to enter a custom email address, then set these properties to "true" to prompt them to verify their settings.

| Property      | Setting          | Description     |
| :------------ | :--------------- | :-------------- |
| `verifyEMailAddress`  | `false` | If set to "true", a dialog asks the user to confirm his Email address. |
| `verifyServerAddress`  | `false` | If set to "true", a dialog asks the user to confirm his Exchange server address. |
| `displayDomainPrefix`  | `false` | If set to "true", the username appears as "DOMAIN\username". Otherwise, the username appears as "username". |

The next settings may provide a better user experience. Be sure to customize the error message to include a Help Desk phone number or contact name.

| Property      | Setting          | Description     |
| :------------ | :--------------- | :-------------- |
| `downloadHeadersOnly`  | `false` | If set to "true", only email headers are downloaded into Outlook. This takes much less time to sync but a user must be online to download and view messages. |
| `hideOnMyComputerFolders`  | `false` | If set to "true", hides local folders. A single Exchange account should do this by default. |
| `unifiedInbox`  | `false` | If set to "true", turns on the Group Similar Folders feature in Outlook menu > Preferences > General. |
| `disableAutodiscover`  | `false` | If set to "true", disables Autodiscover functionality for the Exchange account. Not recommended for mobile devices that may connect to an internal Exchange server address and connect to a different external Exchange server address. |
| `errorMessage`  | `Outlook's setup for your Exchange account failed. Please contact the Help Desk for assistance.` | Customize this error message for your users in case an account setup fails |

#### The rest of the script

The rest of the script requires no modifications unless the Mac administrator chooses to augment its function. If left as-is then it will proceed to:

1. Determine the user name and display name of the current user.
2. Determine the current user’s email address by using dscl to query Active Directory or parsing it from local account information.
3. Ask the user to verify his or her email address and short name if those options are enabled.
4. Configure the Exchange account.
5. Enable Kerberos, if that option is enabled, and set the principal name as short@kerberosRealm.
6. Populate the Me Contact record with the user’s data gathered from Active Directory.
7. Alert the user when an error occurs.

#### Save the script

Save the script as **File Format: Script** with name **Outlook Exchange Setup 5.0.scpt**. Users do not directly interact with this script.

![Save the script as Outlook Exchange Setup 5.0.scpt](https://raw.githubusercontent.com/wiki/talkingmoose/Outlook-Exchange-Setup-5.0/images/savethescript.png)

Note: If you change the name of this script file or its path, be sure to update the name in the OutlookExchangeSetupLaunchAgent.sh shell script.