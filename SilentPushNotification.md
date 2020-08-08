## Overview
- Anywhere between 0 and 5 `SilentPushNotification`(s) are sent to the google firebase service every time a `LocationRequest - TrackingEvent` is processed.
- Each `SilentPushNotification` that is sent to the google firebase service is logged. 
   - Note that each `SilentPushNotification` has its own list of errors that have taken place during processing.

--- 

```csharp
public class SilentPushNotification
{
    // Properties sent in the body of the silent push notification firebase request to google.
    public int? UserInstallationId { get; set; }
    public OSType OSType { get; set; }
    public string AppInfoName { get; set; }
    public string FirebaseToken { get; set; }
    
    // DateTime(s).
    public DateTime InitiallySentOn { get; set; }
    public DateTime? LastSentOn { get; set; }
    
    // Success & error counts for the given SilentPushNotification.
    public int SuccessCount { get; set; }
    public int ErrorCount { get; set; }
    
    // See 'Object Composition => TrackingError'
    public IList<TrackingError> Errors { get; set; }
}
```