As detailed in the page [[The state-transition engine is sovereign]] I believe the current specification of the state transition mechanism is more or less right, and this should be copied over more or less as is.

## Editing

One state will be added, `Editing`. This state will be special, and will be wrapped in a [watchdog timer]. Each time we receive an `ItemChange` event from Outlook, we will set the state of the item to `Editing` and reset the watchdog timer, *except if* the state is currently `Transmitted` (in which case I'm tempted to throw up a dialog box).

When the watchdog timer times out, the state is automatically moved on to `Pending`.

## Items which should not be synced

Will, if placed in state `Pending`, remain in state `Pending` but never be transmitted. We won't implement an additional state for them, because if we did they wouldn't start flowing as soon as configuration changed.