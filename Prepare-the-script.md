This section guides you through configuring the Outlook Exchange Setup 5.0 files.

_Note: Be sure to preserve the Package folder's structure inside the Outlook Exchange Setup 5.0 folder you downloaded. It's designed to facilitate creating an Apple Installer package for deployment._

![Package folder hierarchy](https://raw.githubusercontent.com/wiki/talkingmoose/Outlook-Exchange-Setup-5.0/images/packagefolderhierarchy.png)

#### Server, Preferences and Custom Message Properties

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