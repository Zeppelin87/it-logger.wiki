## Overview
- `TrackingEventType(s)`
    - None = 0,
    - CreateTracking = 1,
    - ActivateInactiveTracking = 2,
    - DeactivateTracking = 3,
    - LocationRequest = 4,
    - LocationResponse = 5,
    - NonRequestedLocationResponse = 6,
    - ResolveTracking = 7

```csharp
public class TrackingLog
{
    // Elasticsearch Id.
    public string Id { get; set; }

    // SQL Primary Key Identifiers.
    public int TrackingId { get; set; }
    public int UserId { get; set; }
    public string TrackingKey { get; set; }
    public string LoadNumber { get; set; }
    public string BookSequenceNumber { get; set; }

    // An enum denoting the current tracking status of a load (Unknown | Active | Inactive | Resolved).
    public TrackingStatus TrackingStatus { get; set; }
    
    // Aggregate location request / response counts.
    public int SuccessfulLocationRequestCount { get; set; }
    public int SuccessfulLocationResponseCount { get; set; }
    public int SuccessfulNonRequestedLocationResponseCount { get; set; }
    
    // An aggregate count of all errors that have taken place while tracking a load.
    public int AggregateErrorCount { get; set; }

    // A list of all tracking related events that have taken place.
    public IList<TrackingEvent> TrackingEvents { get; set; }

    // A list of all silent push notifications, to mobile devices, that have been sent as location requests. 
    public IList<SilentPushNotification> SilentPushNotifications { get; set; }
}
```

