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

[Bisection](https://en.wikipedia.org/wiki/Bisection_method) is a well-known method to find out the true cause from a list of suspects. The basic strategy of a bisection is:

1. Separate the suspects to two groups: A and B. A is a half of the suspects, B is the rest.
2. Remove A or B. Assume that we remove A.
3. Try to reproduce the problem.
4. Does the problem successfully reproduces?
   * If "yes" - when the problem still reproduces - , the real cause exists in the rest suspects (B). Let's separate B to new two groups A2 and B2, and back to the step 2.
   * If "no" - when the problem doesn't reproduce anymore - , the real cause exists in the removed suspects (A). Let's revert the last removal and remove the group you previously left (B). After that, let's separate A to new two groups A2 and B2, and back to the step 2.
5. Repeat steps from 2 to 4 until there is only one suspect is left.
6. Confirm that the problem reproduces successfully when the last suspect exists and doesn't reproduces when the last suspect is removed. Congratulations, the last suspect is the real cause of the problem!




TBD

