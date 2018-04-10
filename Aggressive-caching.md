## SyncState caching

Over time I've discovered a number of things which the system as I inherited did which are absurdly slow, and also led to inconsistencies. For example, there is a wrapper object, called a `SyncState`, which holds transmission control data for each Outlook item. These were held in lists, and the lists were searched serially each time a SyncState was accessed. Not only was this slow, but because it wasn't thread safe you could often find situations in which there were multiple SyncState objects 'wrapping' the same Outlook item, and these could have inconsistent transmission control data.

In the `3.0.11-develop` branch - which we are not currently using - I have implemented a thread-safe hash-table of all SyncStates, keyed from the Outlook items. This means firstly that you always get the same SyncState for a given Outlook item (and so the transmission control data is consistent), but also it is orders of magnitude faster, resulting in substantially improved performance.

## SMTP address caching

Again, when resolving an email address, for users who are using Microsoft Exchange servers, it's necessary to round trip a message over the network to the Exchange server. We have been doing that every time an address was needed. in the `3.0.10-develop` branch I have started caching this information too, and again the speed up is remarkable.

## Conclusion

We should audit the whole application looking for further opportunities for aggressive caching.