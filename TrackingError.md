## Overview
- `TrackingErrorType`s include but are not limited to:
    - None = 0,
    - UserInstallationsDoNotExist = 401,
    - FailedToSendSuccessfulSilentPushNotification = 402,
    - WebServiceException = 800,
    - ValidationFailed = 900,
    - AppConfigRefreshError = 1000,
    - LocationServiceNotInstantiated = 1001,

---

```csharp
public class TrackingError
{
    public TrackingErrorType TrackingErrorType { get; set; }

    // The number of times the tracking error has occurred while processing the associated tracking event.
    public int ErrorCount { get; set; }
    
    // An error message such as, 'Failed to send silent push notifications to a mobile device...'
    public string Message { get; set; }
    
    // This will be populated when an HTTP Request, from the Tracking.Api to a dependent service, results in an error.
    // See 'WebServiceException' below.
    public WebServiceException WebServiceException { get; set; }

    // The source application & method name that the error took place in.
    public string SourceApp { get; set; }
    public string MethodName { get; set; }
    
    // DateTime(s)
    public DateTime CreatedOn { get; set; }
    public DateTime? LastOccurredOn { get; set; }
}
```

---


```csharp
public class WebServiceException
{
    // The type of WebServiceException that took place.
    // Currently this only includes (None | UnsuccessfulCallToFirebase).
    public WebServiceExceptionErrorType WebServiceExceptionErrorType { get; set; }
    
    // The HttpStatusCode returned from a dependent service.
    // Ex: 401, 404, 500...
    public string HttpStatusCode { get; set; }
    
    // The status returned from the dependent service.
    // Ex: 'BadRequest', 'NotFound', 'InternalServerError'
    public string Status { get; set; }
    
    // A message that describes why the Http Request resulted in an error. 
    public string Message { get; set; }
}
```