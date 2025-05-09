# Welcome to the aog + doc!

## Data exchange for Traccar

### [Devices](https://www.traccar.org/api-reference/#tag/Devices/paths/~1devices/post)

POST (From Ekylibre)

payload

```json
{
    "attributes": { "max_speed": 40 },
    "name": "Arion 610",
    "uniqueId": "ARION610_AA123BB",
    "model": "Arion 610"
    "category": "tractor",
    }
```

GET (From AOG)

```json
  {
    "id": 7,
    "attributes": { "max_speed": 40 },
    "groupId": 0,
    "calendarId": 0,
    "name": "Arion 610",
    "uniqueId": "ARION610_AA123BB",
    "status": "unknown",
    "lastUpdate": "2025-05-05T13:15:18.000+00:00",
    "positionId": 10330,
    "phone": null,
    "model": "Arion 610",
    "contact": null,
    "category": "tractor",
    "disabled": false,
    "expirationTime": null
    }
```

### [Positions](https://www.traccar.org/api-reference/#tag/Positions/paths/~1positions/get)

SEND - [UNDER OSMAND PROTOCOL](https://www.traccar.org/osmand/) - (From AOG)

* id or deviceid: The unique identifier for the device. This is a mandatory parameter.
* valid: Indicates if the location is valid. Acceptable values are "true", "false", "1", and "0".
* timestamp: The timestamp of the position. It can be in seconds or milliseconds since epoch, ISO 8601 format, or "yyyy-MM-dd HH:mm:ss" format.
* lat: Latitude of the position. This should be a double value.
* lon: Longitude of the position. This should be a double value.
* location: A comma-separated string in the format "latitude,longitude".
* cell: Cell tower information in the format "mcc,mnc,lac,cellId,signalStrength" or "mcc,mnc,lac,cellId".
* wifi: WiFi access point information in the format "macAddress,signalStrength". For example "00-14-22-01-23-45,-80".
* speed: Speed of the device. Units are configurable with knots as a default.
* bearing or heading: The direction in which the device is moving, in degrees.
* altitude: Altitude of the device in meters.
* accuracy: Accuracy of the position in meters.
* hdop: Horizontal dilution of precision.
* batt: Battery level of the device.
* driverUniqueId: Unique identifier for the driver.
* charge: Indicates if the device is charging. Acceptable values are `true` and `false`.

other attributes for agriculture usage stored in attributes

* toolUniqueId: Tool working number from Ekylibre
* toolName: Tool name from Ekylibre
* workingWidth: Working width from AOG. This should be a double value.
* isWorking: Indicates if the tool of the tractor is in working position. Acceptable values are "true", "false"


GET (From Ekylibre)

```json
 {
    "id": 9919,
    "attributes": {
      "toolUniqueId": "EPAND01"
      "toolName": "épandeur à fumier 6 m",
      "workingWidth": 6.0,
      "isWorking": false,
      "distance": 5912.334438816946,
      "totalDistance": 5915.274736441744,
      "motion": false
    },
    "deviceId": 7,
    "protocol": "osmand",
    "serverTime": "2025-05-05T12:39:15.000+00:00",
    "deviceTime": "2025-05-05T12:39:13.000+00:00",
    "fixTime": "2025-05-05T12:39:13.000+00:00",
    "outdated": false,
    "valid": true,
    "latitude": 47.4492008333333,
    "longitude": -1.57158216666667,
    "altitude": 75.36,
    "speed": 16.5,
    "course": 0,
    "address": null,
    "accuracy": 0.02,
    "network": null,
    "geofenceIds": [1]
  }
```