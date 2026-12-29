# Fint Test Runner
## Description

This checks core-1 health endpoints and returns a report.

## Example test request
Send a `TestRequest` to `POST /{novari-no}/run`.

```json
{
  "baseUrl": "https://api.felleskomponent.no",
  "endpoint": "/administrasjon/personal",
  "clientName": "test-client@client.novari.no"
}
```
**Use a designated client for running the tests, because this service resets the password.**
**Make sure the client has the necessary accesses to run the test.**


## Example report
`POST /{orgName}/run` returns a result for each resource. In this example, the
`person` cache was updated recently, but the `personalressurs` cache has never
been updated. The runner reports `lastUpdated` in milliseconds since the Unix epoch.

```json
{
  "resourceResults": [
    {
      "resource": "person",
      "lastUpdated": 1798531200000,
      "size": 1240,
      "status": "OK",
      "message": ""
    },
    {
      "resource": "personalressurs",
      "lastUpdated": 0,
      "size": 0,
      "status": "FAILED",
      "message": "Cache has never been updated."
    }
  ],
  "message": ""
}
```
