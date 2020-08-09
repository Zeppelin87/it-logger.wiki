## A Simple TrackingLog Example
- The `_source` property contains the actual TrackingLog.
- A `TrackingLog` is the representation of all `TrackingEvents`, `TrackingErrors` & `SilentPushNotificaitons` that occur while processing a `Tracking` object on a load. 
- In this example `TrackingEvents` & `SilentPushNotificaitons` are null, which will be a rare occurrence in prod.

```javascript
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

---

## TrackingLog with TrackingEvents
- There are 3 `TrackingEvent(s)` on this `TrackingLog`.
   - TrackingEventType = 1 = Create Tracking
   - TrackingEventType = 2 = ActivateInactiveTracking
   - TrackingEventType = 7 = ResolveTracking
- 1st event shows that a `Tracking` object was created on a load in an inactive state.
   - The `message` field shows that consent is still required before the load can be tracked.
- 2nd event shows that the inactive `Tracking` object was updated to an active state.
- 3rd and final event shows that the `Tracking` object was resolved.
   - Note that the `trackingStatus` property on the parent `TrackingLog` is set to 4, which equals `Resolved`.
 
```javascript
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
        "trackingStatus" : 4,
        "successfulLocationRequestCount" : 0,
        "successfulLocationResponseCount" : 0,
        "successfulNonRequestedLocationResponseCount" : 0,
        "aggregateErrorCount" : 0,
        "createdOn" : "2020-07-28T03:44:42.3636774Z",
        "trackingEvents" : [
          {
            "trackingEventType" : 1,
            "successCount" : 1,
            "errorCount" : 0,
            "message" : "Create Inactive Tracking - Requires Consent",
            "sourceApp" : "NavisphereCarrier.Tracking.Api",
            "methodName" : "TrackingService.Create(tracking)",
            "userInstallationId" : 0,
            "createdOn" : "2020-07-28T03:44:42.3647Z"
          },
          {
            "trackingEventType" : 2,
            "successCount" : 1,
            "errorCount" : 0,
            "message" : "Activate Tracking",
            "sourceApp" : "NavisphereCarrier.Tracking.Api",
            "methodName" : "TrackingService.Update(tracking)",
            "userInstallationId" : 0,
            "createdOn" : "2020-07-28T03:44:42.3647Z"
          },
          {
            "trackingEventType" : 7,
            "successCount" : 1,
            "errorCount" : 0,
            "message" : "Tracking Resolved",
            "sourceApp" : "NavisphereCarrier.Tracking.Api",
            "methodName" : "TrackingService.Create(tracking)",
            "userInstallationId" : 0,
            "createdOn" : "2020-07-28T03:44:42.3656737Z"
          }
        ],
        "silentPushNotifications" : []
    }
}
```

---

## TrackingLog with Events, Errors & SilentPushNotifications
- This example `TrackingLog` has been truncated to only show the `LocationRequest` tracking event.
- Notice that the parent level `successfulLocationRequestCount` property is set to 3 (i.e. processing LocationRequests has succeeded 3 times).
   - The parent level `aggregateErrorCount` is however equal to 1, which indicates that the LocationRequest event resulted in an error once while processing.
- More information about the error that took place can be found on the `trackingEvent(s)` `errors` collection.
   - This particular example shows that, "An error occurred while sending a SilentPushNotification to the Google Firebase Service". 
- Also note that the `SilentPushNotification` was added to the `TrackingLog`.
   - Information about each `SilentPushNotification` that the server attempts to send to a mobile device is logged.
   - Each `SilentPushNotification` is equipped with its own `successCount`, `errorCount`, and list of `errors`.
- The `userInstallationId` property, found on both the `TrackingEvent` & `SilentPushNotification`, can be used to correlate app installations with successful processing of a `SilentPushNotification` 
```javascript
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
      "trackingStatus" : 1,
      "successfulLocationRequestCount" : 3,
      "successfulLocationResponseCount" : 0,
      "successfulNonRequestedLocationResponseCount" : 0,
      "aggregateErrorCount" : 1,
      "createdOn" : "2020-07-28T03:44:42.3636774Z",
      "trackingEvents" : [
        {
          "trackingEventType" : 4,
          "successCount" : 3,
          "errorCount" : 1,
          "message" : "Successfully sent location request to mobile device.",
          "sourceApp" : "NavisphereCarrier.Tracking.Api",
          "methodName" : "TrackingRequestService.Create(trackingKey, trackingRequest)",
          "userInstallationId" : 1269,
          "createdOn" : "2020-07-27T22:44:42.3656737-05:00",
          "errors" : [
            {
              "trackingErrorType" : 800,
              "errorCount" : 1,
              "message" : "An error occurred while sending a SilentPushNotification to the Google Firebase Service",
              "webServiceException" : {
                "webServiceExceptionErrorType" : 400,
                "httpStatusCode" : "401",
                "status" : "BAD_REQUEST",
                "message" : "Google FCM exception occurred due to missing request body"
              },
              "sourceApp" : "NavisphereCarrier.Tracking.Api",
              "methodName" : "TrackingService.Update(tracking)",
              "initiallyOccurredOn" : "2020-07-27T22:44:42.3656737-05:00"
            }
          ]
        },
      ],
      "silentPushNotifications" : [
          {
          "userInstallationId" : 1269,
          "osType" : 1,
          "appInfoName" : "NavisphereCarrier_iOS",
          "firebaseToken" : "a6f7b0a6-4a5e-457f-b3bf-eb8f0e9098ad",
          "initiallySentOn" : "2020-07-27T22:44:42.3636774-05:00",
          "lastSentOn" : "2020-07-27T22:44:42.3647-05:00",
          "successCount" : 3,
          "errorCount" : 1,
          "errors" : [
            {
              "trackingErrorType" : 800,
              "errorCount" : 1,
              "message" : "An error occurred while sending a SilentPushNotification to the Google Firebase Service",
              "webServiceException" : {
                "webServiceExceptionErrorType" : 400,
                "httpStatusCode" : "401",
                "status" : "BAD_REQUEST",
                "message" : "Google FCM exception occurred due to missing request body"
              },
              "sourceApp" : "NavisphereCarrier.Tracking.Api",
              "methodName" : "TrackingService.Update(tracking)",
              "initiallyOccurredOn" : "2020-07-27T22:44:42.3647-05:00"
            }
          ]
        }
      ]
    }
}
```