This add-in has been built without any overall architectural documentation, or if there ever was any it has been lost along the way. At the time I inherited the codebase there was no inline documentation at all, and no accompanying explanatory documents. I've tried to remedy that as I've worked, but essentially there are still areas of the code whose intention I don't really understand.

Consequently, it's no surprise that the various maintainers - including me - have patched things where they broke, and although I've put a lot of effort into refactoring and cleaning up the codebase there's still enormous amounts of ad-hocery, and of code which because I haven't had time to fully study it I've left alone. This is not a good situation.

The consequence is that we have a system which really should be doing something very small and constrained, which sprawls to thousands of lines of code in hundreds of classes.

My instinct is, literally, to tear it up and start again.