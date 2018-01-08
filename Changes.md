This page archives changes documented, generally code changes, not content or building changes, however they can be listed in their own area separately.
# Code changes
## 2018 week 1
1. If you see (or have seen) an error or message regarding `__unloggedin_look_command`, don't bother to report and don't be concerned. It's Evennia-related development.
1. WHO for regular users now sorts alphabetically by character name. For superusers, WHO sorts by account name. (Pre-login WHO is still in order by arrival.)
1. Small tweek to `sweep` allows staff to sweep objects remotely. If you want something within reason swept, but can't, just ask.
1. For staff, `locate` command (an alias of find) gives the location of an object (if it has a location - it might be in "Nothingness") in addition to its name, aliases, and database number.  For users, if you've misplaced something, just ask and we can probably find it.
1. Fixed new character typing `change` command for first and second time causing error message. Error occurred only on new character and only when typing `change` without any parameters the first two times. Reproduced on test server and fix tested/verified good.
> TypeError: 'NoneType' object is not iterable
User input was: 'change'.
6. Added `change desc` and `change desc to` parsing to edit object's description.  Several users attempted this parse.
1. Want to see yourself listed in `glance` ?  Try it with the new /all option.  As with any option, you can use the first letter or two for short, so `glance/a` works.
2. Slight tweaks to connect/login experience. Connect screen isn't shown when auto-logging in. It doesn't appear unless the connection is idle for 0.6 seconds, giving it a sort of old style BBS loading look.  Connect screen is also now less verbose.