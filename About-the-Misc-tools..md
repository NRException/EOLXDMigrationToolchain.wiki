### About the Misc tools

These are some tools that are helpful throughout the migration process, but aren't integral to it's function.

**S-X-CompareADAttribs.ps1** - This script will take two UPN's and grab all of their attributes out of AD, this can be helpful if you're seeing odd clashes with accounts between two different domains, or within the same domain. This script is actually a copy of one that I found online, and I cannot take credit for it. The blog for this script can be found here; http://pleasework.robbievance.net/howto-easily-compare-ad-attributes-between-users/. Nice job Robbie!

**S-X-CompileInToOut.ps1** - This script is helpful for troubleshooting the S1-MailEnable.ps1 script, if it cannot find the users, all it does is compile an in file to an out file, and does not mail enable the users. It's rarely used, but can be helpful.