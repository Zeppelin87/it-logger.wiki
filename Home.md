## TrackingLog in its simplest form
- The `_source` property contains the actual TrackingLog.
- A `TrackingLog` is the representation of all `TrackingEvents`, `TrackingErrors` & `SilentPushNotificaitons` that occur while processing a `Tracking` object on a load. 
- In this example `TrackingEvents` & `SilentPushNotificaitons` are null, which will be a rare occurrence in prod.

```
{
    "_index" : "navcarrier_trackinglog",
    "_type" : "trackinglog",
    "_id" : "24d98be3-c5ae-4042-9b09-2d1b65466f36",
    "_score" : 1.0,
    "_source" : {
        "id" : "24d98be3-c5ae-4042-9b09-2d1b65466f36",
        "trackingId" : 952929,
        "userId" : 123456,
        "trackingKey" : "101202303_0",
        "loadNumber" : 101202303,
        "bookSequenceNumber" : 0,
        "trackingStatus" : 0,
        "successfulLocationRequestCount" : 0,
        "successfulLocationResponseCount" : 0,
        "successfulNonRequestedLocationResponseCount" : 0,
        "aggregateErrorCount" : 0,
        "createdOn" : "2020-07-28T03:44:42.3636774Z",
        "trackingEvents" : [],
        "silentPushNotifications" : []
    }
}
```