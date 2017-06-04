Deploy Office 2016 for Mac using your preferred deployment tool or manually install it by double-clicking the installer package.

Note: The **Outlook Exchange Setup 5.5.0.scpt** AppleScript assumes you’re using a volume license edition of Office and not Office 365. Office 365 not only requires activation but also supports Autodiscover. You don’t need this script where Autodiscover already works.

If using this script anyway, Office 365 customers should remove the `kSubUIAppCompletedFirstRunSetup1507` key and its value from the Microsoft Outlook 2016 First Run configuration profile or the Microsoft_Outlook_2016_First_Run.mobileconfig file to allow users to activate Office. Once activated, the script will proceed with the Outlook setup.