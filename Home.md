**Welcome to the EOLXDMigrationToolchain wiki!**

There are a few Wiki pages on here that describe the different purposes of the different scripts.
Please feel free to flick through these if you need any help!

If you're just getting started, i'd head on over to the README on the front page, and then head over to the Mailbox Migration Script Configuration page.

**Why were these scripts created?**

The long and short of it is, we had a lot of users to migrate! We had to clearly define who we were moving and when.
In our specific case, we had a legacy domain with a two-way trust between another domain which for these purposes, we're going to call the "destination" domain, those accounts were then synchronised from the Destination domain to office 365. These scripts allowed us to move the users mailboxes from our legacy domain to our new destination domain, and then pull those mailboxes from our destination domain to office 365.

**Why might these scripts benefit me?**

Well, if you're going through an exchange online migration from any domain, one of these scripts may be helpful to you! Especially if you don't have the time to write powershell yourself.

