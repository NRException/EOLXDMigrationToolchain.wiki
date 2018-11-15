### Using the Mailbox Migration misc tools

This page covers all of the misc tools within the Mailbox Migration folder.

**S-X-BatchEnableLicenses** - This script was designed to enable Exchange Online Plan 1 licenses to all users given to it within a CSV produced by step 2 of the migration process. You'll need an account in your tenant that can log-in and assign licenses to users. This script also sets the country code to GB (united kingdom), so you may need to modify this to your liking.
The following commands may be useful to you:

Connect-MsolService - Connects you to your tenant to run MSOL specific commands.
Get-MsolAccountSku - This grabs all licenses available to your tenant.

This script also validates the license application process, so it will tell you if it fails! It's quite in-efficient though, so it may take some time to complete for a few hundred users.

**S-X-CancelAllMoveRequests** - This script is a sort of panic button, it will allow you supply a CSV produced in step 2 of the migration process and it will remove all mailbox move requests specified within a CSV immediately.

**S-X-GetMoveRequestStatus** - This script will show the output of a set of move requests specified by a CSV produced in step 2, this can be helpful if you're running multiple batches of move requests!
