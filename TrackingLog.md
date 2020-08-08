## Overview
- A `TrackingLog` is the parent object.
- Its properties can be grouped into the conceptual categories listed below.

---

### Hey

```csharp
public class TrackingLog
{
    // Elasticsearch Id.
    public string Id { get; set; }

    // SQL Primary Key Identifiers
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

    // A list of tracking specific events that have taken place.
    public IList<TrackingEvent> TrackingEvents { get; set; }

    // A list of all silent push notifications, to mobile devices, that have been sent as location requests. 
    public IList<SilentPushNotification> SilentPushNotifications { get; set; }
}
```

---

### SQL Primary Key Identifiers
```csharp
public int TrackingId { get; set; }
public int UserId { get; set; }
public string TrackingKey { get; set; }
public string LoadNumber { get; set; }
public string BookSequenceNumber { get; set; }
```

---

### Current TrackingStatus
- An enum that denotes the current tracking status of a load.

```csharp
public enum TrackingStatus
{
    Unknown = 0,
    Active = 1,
    Inactive = 2,
    Resolved = 4
}
```

---

### Aggregate Location Request/Response Counts. (Also Includes An Aggregate Error Count)

```csharp
public int AggregateErrorCount { get; set; }
public int SuccessfulLocationRequestCount { get; set; }
public int SuccessfulLocationResponseCount { get; set; }
public int SuccessfulNonRequestedLocationResponseCount { get; set; }
```
---

### A List of TrackingEvent(s)

---

### A List of SilentPushNotification(s)

