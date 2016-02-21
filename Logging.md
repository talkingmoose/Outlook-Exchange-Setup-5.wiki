During the Exchange account setup, the **Outlook Exchange Setup 5.2.1.scpt** or later AppleScript logs information to the user's Logs folder:

`Macintosh HD > Users > homefolder > Library > Logs > OutlookExchangeSetup5.log`

**Example log**

This section verifies the **OutlookExchangeSetupLaunchAgent.sh** script has run at login and identified the user has not yet launched Outlook. It then created a launch agent to watch for Outlook's first run.

```
2/21/16 12:56:34 PM	Folder "/Users/mmoose/Library/Group Containers/UBF8T346G9.Office" does not exist.
2/21/16 12:56:34 PM	Create folder "/Users/mmoose/Library/Group Containters/UBF8T346G9.Office": Successful.
2/21/16 12:56:34 PM	Create empty file "/Users/mmoose/Library/Group Containers/UBF8T346G9.Office/OutlookProfile.plist": Successful.
2/21/16 12:56:34 PM	Create folder "/Users/mmoose/Library/LaunchAgents": Successful.
2/21/16 12:56:34 PM	Create launch agent "/Users/mmoose/Library/LaunchAgents/net.talkingmoose.OutlookExchangeSetup5.plist": Successful.
2/21/16 12:56:34 PM	Set launch agent permissions to 644 (-rw-r--r--): Successful.
2/21/16 12:56:34 PM	Load launch agent: Successful.
```

This section verifies Outlook was launched. It details the settings from the **Outlook Exchange Setup 5.2.1.scpt** AppleScript, the current user information gathered from the computer and/or Active Directory, account creation and script cleanup processes.

```
2/21/16 12:58:06 PM	Starting Exchange account setup...
2/21/16 12:58:06 PM	Script: Outlook Exchange Setup 5.2.1

2/21/16 12:58:06 PM	Setup properties...
2/21/16 12:58:06 PM	Use Kerberos: true
2/21/16 12:58:06 PM	Exchange Server: exchange.talkingmoose.net
2/21/16 12:58:06 PM	Exchange Server Requires SSL: true
2/21/16 12:58:06 PM	Exchange Server Port: 443
2/21/16 12:58:06 PM	Directory Server: gc.talkingmoose.net
2/21/16 12:58:06 PM	Directory Server Requires Authentication: true
2/21/16 12:58:06 PM	Directory Server Requires SSL: true
2/21/16 12:58:06 PM	Directory Server SSL Port: 3269
2/21/16 12:58:06 PM	Directory Server Maximum Results: 1000
2/21/16 12:58:06 PM	Directory Server Search Base: 
2/21/16 12:58:06 PM	Get User Information from Active Directory: true

2/21/16 12:58:06 PM	Verify Email Address: true
2/21/16 12:58:06 PM	Verify Server Address: true
2/21/16 12:58:06 PM	Display Domain Prefix: false
2/21/16 12:58:06 PM	Download Headers Only: true
2/21/16 12:58:06 PM	Hide On My Computer Folders: true
2/21/16 12:58:06 PM	Unified Inbox: false
2/21/16 12:58:06 PM	Disable Autodiscover: false
2/21/16 12:58:06 PM	Error Message text: Outlook's setup for your Exchange account failed. Please contact the Help Desk for assistance.

2/21/16 12:58:06 PM	User information...
2/21/16 12:58:06 PM	First Name: Martin
2/21/16 12:58:06 PM	Last Name: Moose
2/21/16 12:58:06 PM	Email Address: mmoose@talkingmoose.net
2/21/16 12:58:06 PM	Department: Engineering
2/21/16 12:58:06 PM	Office: Saint Paul
2/21/16 12:58:06 PM	Company: Talking Moose Industries
2/21/16 12:58:06 PM	Work Phone: (612) 555-1212
2/21/16 12:58:06 PM	Mobile Phone: (612) 555-0000
2/21/16 12:58:06 PM	FAX: (612) 555-1234
2/21/16 12:58:06 PM	Title: Senior Solutions Architect
2/21/16 12:58:06 PM	Street: 1313 Mockingbird Lane
2/21/16 12:58:06 PM	City: Saint Paul
2/21/16 12:58:06 PM	State: MN
2/21/16 12:58:06 PM	Postal Code: 55119
2/21/16 12:58:06 PM	Country: United States
2/21/16 12:58:06 PM	Web Page: http://talkingmoose.net

2/21/16 12:58:08 PM	Set Group Similar Folders to false: Successful.
2/21/16 12:58:08 PM	Set Hide On My Computer Folders to true: Successful.
2/21/16 12:58:11 PM	Create Exchange account: Successful.
2/21/16 12:58:11 PM	Populate Me Contact information: Successful.
2/21/16 12:58:11 PM	Set Outlook as default mail, calendar and contacts application: Successful.
2/21/16 12:58:11 PM	Delete OutlookExchangeSetup5.plist file from user LaunchAgents folder: Successful.
```