The current addin, 'version 3', has separate synchronisers for each relevant module, each of which periodically (every 5 minutes) requests from CRM all details of all the records in the module. That seems to me absurdly wasteful of network resource. 

## Request details of every item only at startup

Instead of requesting full details of every item every poll, we should request every item at startup only, and subsequently request only details of those items which have changed since the last poll.

It would be possible to request only ids and `last_modified` date/times at startup, but that would result in having to request individual items which would entail more network and database resource usage.

## Push considered harmful

It also, separately from polling, pushes items which are created and amended in Outlook to CRM. This may initially seem sensible, but as Outlook may announce the creation of the same object to us multiple times, and tells us that an object has been updated every few keystrokes but doesn't tell us when the window has been closed, deciding when it is appropriate to transmit changes to CRM currently involves an enormous amount of ad-hoc logic.

## Deciding when to transmit

I propose that we ignore the `ItemAdded` event altogether, since every item added through the user interface is subsequently changed. The `ItemChange` event will trigger the `Editing` => `Pending` sequence as detailed in [[State transition mechanism]]. Transmission will happen once in each polling cycle; every item marked pending will be transmitted.