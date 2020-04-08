## Critical Bugs

[Nightly GTK3 PPA packages miss python-cairo dependency](https://bugs.launchpad.net/terminator/+bug/1668575) really old, not applicable. 

[CTRL+} and CTRL+{ do not work as keybindings](https://bugs.launchpad.net/terminator/+bug/999897) Still a bug.  Fixing it will be ... interesting

[URL highlighting broken with VTE 0.60](https://bugs.launchpad.net/terminator/+bug/1867746) Fixed in GH.  

## High Bugs

[Right click and "hide on lose focus"](https://bugs.launchpad.net/terminator/+bug/843674) Valuable, should be ported. 

[Terminator crashes on startup if Python 3.x is default Python interpreter](https://bugs.launchpad.net/terminator/+bug/1721991) fixed. obviously

## Medium Bugs

[Tabs resize with horizontal split, doesn't properly fill space](https://bugs.launchpad.net/terminator/+bug/566105 ) ancient, can't repro, assume fixed. 

[$PWD is defaulting to / in split window when using screen with exec](https://bugs.launchpad.net/terminator/+bug/1110773), anyone else want to try to reproduce this?

[Inconsistent behaviour when hiding window](https://bugs.launchpad.net/terminator/+bug/1201724) cannot reproduce with current code, assuming fixed.

[No way to bring Terminator back when is minimized](https://bugs.launchpad.net/terminator/+bug/1390181) Honestly, this seems like the user painted himself into a corner.  

[Prefs Layout Gtk TreeView does not scroll to highlighted item even though the path is good] (https://bugs.launchpad.net/terminator/+bug/1474878) not so much a bug as a cri-de-coeur from @oddbodd.

[Restore windows after maximising one terminal doesn't restore to correct size](https://bugs.launchpad.net/terminator/+bug/1492047) Tried reproducing this using the config given in the bug and couldn't

[non english keyboard breaks shortcuts](https://bugs.launchpad.net/terminator/+bug/1503313) Don't have a non-english kb to try this on, but I doubt it's still a problem as at least two of our users are from DE

[Tab doesn't always close when exiting all panes](https://bugs.launchpad.net/terminator/+bug/1515915) Meh

[Default profile details wrong if launched with -p <not default>](https://bugs.launchpad.net/terminator/+bug/1521284) file this one under "Prefs UI is a mess"

[keyboard input was recognized two times in broadcast group mode](https://bugs.launchpad.net/terminator/+bug/1531043) Cannot reproduce

[launching new Terminator switches tabs on existing ones](https://bugs.launchpad.net/terminator/+bug/1589473) Cannot reproduce, but the scenario is pretty hairy, so I'm not sure it's fixed

[middle mouse button paste only on one terminal](https://bugs.launchpad.net/terminator/+bug/1693497) marked as "Fix Committed" so assuming it's in the code that was ported to python3
