The rest of the script requires no modifications unless the Mac administrator chooses to augment its function. If left as-is then it will proceed to:

1. Determine the user name and display name of the current user.
2. Determine the current user’s email address by using dscl to query Active Directory or parsing it from local account information.
3. Ask the user to verify his or her email address and short name if those options are enabled.
4. Configure the Exchange account.
5. Enable Kerberos, if that option is enabled, and set the principal name as short<nolink>@kerberosRealm.
6. Populate the Me Contact record with the user’s data gathered from Active Directory.
7. Alert the user when an error occurs.