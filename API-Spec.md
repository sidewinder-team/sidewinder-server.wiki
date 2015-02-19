# Sidewinder server API

## Registering a device

```
POST /devices
    
    {"deviceToken": "SDFLKJSDFLKJDSLFKJSDFLKFDS"}

-->
HTTP/1.1 201 Created

    {"deviceId": "SDFLKJSDFLKJDSLFKJSDFLKFDS"}
```

## Subscribing to a Travis job

```
POST /devices/SDFLKJSDFLKJDSLFKJSDFLKFDS/jobs

    {"travisRepository": "sidewinder-team/sidewinder-ios"}

-->
HTTP/1.1 201 Created

    {"jobId": "sidewinder-team/sidewinder-ios" }
```

## Unsubscribing from a Travis job

```
DELETE /devices/SDFLKJSDFLKJDSLFKJSDFLKFDS/jobs/sidewinder-team/sidewinder-ios

-->
HTTP/1.1 200 OK
```
