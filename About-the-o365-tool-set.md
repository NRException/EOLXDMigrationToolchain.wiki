### About the o365 tool set

The scripts defined below are very helpful in provisioning office 365 related objects, such as calendar permissions etc. Some of these scripts are helper scripts, some of them are tools;

**S-X-AddEOLCalendarPermissions.ps1** - This script batch provisions permissions for calendars within exchange online, as when you copy a mailbox the permissions can get reset, or end up in a half-provisioned state. This script takes a CSV from the C:\Scripts\Exchange Migration\o365\CSVs\CalendarPermissions\ directory (there's an example CSV in there). And will add the calendar permissions specified, if you'd like to see the different permission options you can provision, you can find them here: https://docs.microsoft.com/en-us/powershell/module/exchange/mailboxes/set-mailboxfolderpermission?view=exchange-ps under the "-accessrights" subheading.

**S-X-ConnectToEOL.ps1** - This script connects your powershell session to exchange online! Simple as that.

**S-X-ConvertEOLMeetingRooms.ps1** - This script converts all mailboxes specified in a migration OUT csv to a room mailbox, this can be useful for batch-provisioning room mailboxes.

**S-X-GetDuplicateMSOLAddresses.ps1** - This script uses some regex trickery to see if it can match any proxy addresses of a given user against your whole user base within office 365. This can be helpful for checking on any ADSync issues.