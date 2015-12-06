Outlook Exchange Setup 5.0 works best when run on Macs bound to Active Directory. It can retrieve all user information from a user's AD account. Therefore, it has only one property to set.

| Property      | Setting          | Description     |
| :------------ | :--------------- | :-------------- |
| `getUserInformationFromActiveDirectory`  | `true` | If Macs are bound to Active Directory they can probably use dscl to return the current user's email address, phone number, title, etc. Use Active Directory when possible, otherwise complete the next section. |