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
    public string LoadNumber => !string.IsNullOrEmpty(TrackingKey) ? TrackingKey.Split('_')[0] : "";
    public string BookSequenceNumber => !string.IsNullOrEmpty(TrackingKey) ? TrackingKey.Split('_')[1] : "";

    // An enum denoting the current tracking status for a load (Unknown | Active | Inactive | Resolved)
    public TrackingStatus TrackingStatus { get; set; }
    public int SuccessfulLocationRequestCount { get; set; }
    public int SuccessfulLocationResponseCount { get; set; }
    public int SuccessfulNonRequestedLocationResponseCount { get; set; }
    public int AggregateErrorCount { get; set; }
    public DateTime CreatedOn { get; set; }
    public IList<TrackingEvent> TrackingEvents { get; set; }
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

