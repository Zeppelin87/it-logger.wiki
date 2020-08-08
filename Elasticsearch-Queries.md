## How To Run Elasticsearch Queries in Kibana
- EXPLAIN... HOW TO NAVIGATE TO KIBANA LINK & USE OF 'DEV TOOL -> CONSOLE FOR EXECUTING QUERIES'

---


### Basic `Match All` Query
- MATCH ALL QUERY GOES HERE!

- This match all query, by default, returns a total of 'FILL_IN_NUMBER_OF_RESULTS_RETURNED_VIA_ES_CONSOLE' `TrackingLog`(s).
- It also includes the following useful high level elastic index metrics listed below.

-JSON REPRESENTATION OF THE HIGH LEVEL TOTAL TRACKINGLOG COUNT ETC

---

### Get `TrackingLog` by `TrackingId`
- NOTE: explain how this query returns either 0 or 1 specific `TrackingLog`
   - then explain how Get by TrackingKey may return multiple `TrackingLog(s)` below.

---

### Get `TrackingLog` by `TrackingKey`
- NOTE: explain how Get by TrackingKey may return multiple `TrackingLog(s)`.

---

### Get All `Loads` With `Active` Tracking
- NOTE: explain how this same query can be used for (Active | Inactive | Resolved) trackings. 

---

### Get All `TrackingLog(s)` with a `CreatedOn` DateTime greater than `x`.
- NOTE: DateTime is stored in UTC now central time zone. 

---

### Get All `TrackingLog(s)` with at least 1 Successful `LocationRequest`  
- 

---

### Get All `TrackingLog(s)` with at least 1 Successful `LocationResponse`
- 

---

### Get All `TrackingLog(s)` with at least 1 Successful `NonRequestedLocationResponse`
- 

---

### Get All `TrackingLog(s)` with an `AggregateErrorCount` of at least `x`.
- NOTE: explain how this returns all `TrackingLog(s)` with at least x amount of errors.
- You query based off of the `TrackingLog.AggregateErrorCount` field.

---



