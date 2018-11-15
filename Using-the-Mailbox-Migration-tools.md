### Using the Mailbox Migration tools

Assuming that you've configured the scripts correctly, you're now ready to start using the mailbox migration tools.
This toolchain will facilitate the move of a batch of users defined within a CSV, with three steps. **If you're just migrating a mailbox from a single domain, and not cross domain, you can use the "S3-LaunchMoveRequest.ps1" script to facilitate this.**

The process that I had devised within our migration strategy was as follows:

1: **Ensure all of the target users have been ADMT'd to your new destination domain**, and their mail address field within AD has been populated.

2: **Create a CSV within C:\Scripts\Exchange Migration\CSVs\in**, using the example CSV as a template, populate all of your target users in here by their Display Name within AD.

3: **Run "S1-MailEnable.ps1"** and point it to the CSV created in step 2. This will mail enable the users defined within your CSV on your target domain. It will also tell you if it can't find them within your target domain, this could be down to you not naming the user within the CSV correctly, ensure you copy their displayname from AD to the CSV 1:1. This could also be down to replication time, however this may vary from deployment to deployment. When you run this script, it actually populates another CSV in a level above called "out", this gives all of the other scripts in the toolchain all of the information they need for the target user, S1-MailEnable is crucial to creating this file, if the users mail address cannot be found, it will not be populated within the CSV and will need to be added manually.

4: **Run "S2-PrepareMoveRequest.ps1"** and point it to the CSV created in step 2. This prepares both the source and target domain to pull the mailbox accross to your target domain, this will require domain administrator credentials to be entered in a fully qualified manner IE: "Contoso\test-admin".

5: **Run "S3-LaunchMoveRequests.ps1"** and point it to the CSV created in step 2. This will create the move request immediately (this does not mean the mailbox will move immediately). Once all of the move requests have been created, it will periodically update you with the status of all of the move requests every 5 minutes. You may hit CTRL+C to exit this loop.

6: You'll then need to create a new migration job within your office 365 exchange online portal, that is out of scope of this GIT, but you can find the documentation here: https://docs.microsoft.com/en-us/exchange/hybrid-deployment/move-mailboxes