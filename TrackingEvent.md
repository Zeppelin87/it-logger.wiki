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
public class TrackingEvent
{
    // An enum that denotes the type of tracking event.
    // See 'TrackingEventType(s) above.
    public TrackingEventType TrackingEventType { get; set; }
    
    // A count of how many times the processing of a tracking event succeeded or resulted in an error.
    public int SuccessCount { get; set; }
    public int ErrorCount { get; set; }
    
    // A message such as, 'Successfully sent location request to a mobile device...'
    public string Message { get; set; }
    
    // The source application & method name that the event took place in.
    public string SourceApp { get; set; }
    public string MethodName { get; set; }
    
    // Used for LocationResponse equality checks.
    public int? UserInstallationId { get; set; }
    public string ApplicationName { get; set; }
    
    // DateTime(s).
    public DateTime InitiallyOccurredOn { get; set; }
    public DateTime? LastUpdatedOn { get; set; }
    
    // A list errors that occurred while processing the given tracking event.
    public IList<TrackingError> Errors { get; set; }
}
```

