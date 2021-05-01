Before reporting a new issue to the issue tracker, please narrow down conditions to reproduce the problem you saw. Too less information report like `Tabs are not restored` will not fixed easily, and such a report often steals our time to investigate. There is [a description about methods to start Firefox safely without any data loss](https://github.com/piroor/treestyletab/wiki/How-to-run-Firefox-with-a-clean-profile), but sometimes it can be hard to investigate minimum conditions to reproduce the problem from scratch.

This page describes how I (the original author of TST) ordinarily investigate when a problem happens.

-----

In short there are two steps:

1. Prepare a testing environment with cloned your profile you ordinarily use.
2. Bisect contents of the profile to narrow down conditions.

Let's describe details.

## Prepare a testing environment

1. Create a new clean profile. Assume that [you've prepared a testing environment with another installation](https://github.com/piroor/treestyletab/wiki/How-to-run-Firefox-with-a-clean-profile): for example, assume that the ordinal installation is `C:\Program Files\Mozilla Firefox` and the testing installation is `C:\Program Files\Mozilla Firefox Debug`. Now we refer them as "default" and "debug".
2. Go to the "debug" profile folder. Starting the "debug" firefox, open `about:support` (Help => More Troubleshooting Information) and click the button "Open Folder" in a row with the label "Profile Folder", and quit the Firefox.
3. A folder is opened: we refer it as the "debug" profile for now.
4. Delete all files in the "debug" profile.
5. Go to the "default" profile folder. Starting the "default" firefox, open `about:support` (Help => More Troubleshooting Information) and click the button "Open Folder" in a row with the label "Profile Folder", and quit the Firefox.
6. A folder is opened: we refer it as the "default" profile for now.
7. Copy all contents of the "default" profile, to the new "debug" profile.
8. Create a backup of the "debug" profile. For example, copy it to the desktop.

Now you have three profiles:

* "default" profile
* "debug" profile
* a backup of "debug" profile

and you are ready to do a bisection.


## Bisect contents of the profile

TBD

