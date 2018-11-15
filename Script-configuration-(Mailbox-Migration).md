### Script configuration (Mailbox Migration)

**Before using your initial install, you'll need to configure a few parameters within the Mailbox Migration scripts for them to work correctly.**

**Open C:\Scripts\Exchange Migration\Mailbox Migration\S2-PrepareMoveRequest.ps1** and change the variable "$SourceDomain" to equal the domain that you're migrating your mailboxes from. In this commit it is just "Contoso" by default.

**Open C:\Scripts\Exchange Migration\Mailbox Migration\S3-LaunchMoveRequest.ps1** and change the following variables to match your office 365 tenant and hybrid configuration;

$TargetDeliveryDomain - This is your office 365 tenant domain, here in this example it is just "contoso.mail.onmicrosoft.com", your example could be "mycompany.mail.onmicrosoft.com".

$RemoteHostName - This is your publicly facing DNS name for your hybrid exchange server.

$TargetDatabase - This is the migration database name, you'll need to create one within office 365 before attempting any migrations, all mailboxes that are migrated will appear here.

**You'll also need to change the string for "Identity" on line 11 from "Contoso" to your destination domain!**

And that's it, you're all ready to go! Please go to the "Using the Mailbox Migration tools" page if you require further guidance.