# room/available

Returns information about available rooms for a specific search criteria.


## Endpoint definition

`api/v2/room/available

## HTTP method

<span class="label label-primary">POST</span>

## Parameters

| Parameter | Description | Data Type |
|-----------|------|----------|
| LevelId | *Optional*. The floor Id registered in "Levels" Table . | integer |
| LocationId | *Optional*. The Location Id registered in "Locations" table| integer|
| StartTime | *Required*. The time from which we want to search available rooms | dateTime |
| EndTime | *Required*. The time until which we want to search available rooms | dateTime |
| Resources | *Optional*. The collection of enum values that represent resources. I.E "LCD TV" | Enum flags|
| Capacity | *Optional*. The amount of seats a room has been registered with in "Rooms" table | integer |
| IsThereExternalGuests | *Required*. Specifies whether external guests will be in the meeting | Bool |
| IsCatering | *Required*. Specifies whether the meeting requires catering | Bool |
| RoomType | *Optional*. The type of room we want to search for (MeetingRoom or trainingRoom)| Enum |
| IsOnlyManagedRooms | *Optional*. Asking Jack for clarification | bool |

## Sample request

```
curl -I -X POST
"https://Idunnowhatstheurlgottaaskjack/api/v2/room/available
```

## Sample response (Replace with ours)

```json
[
  {
    "level": {
      "id": 0,
      "name": null
    },
    "rooms": [
      {
        "id": 0,
        "geoIdStr": null,
        "levelGeoIdStr": null,
        "geoCommunityId": null,
        "geoDrawingId": null,
        "resourceId": null,
        "name": null,
        "floorPlan": null,
        "floorPlanUrl": null,
        "resources": 0,
        "levelName": null,
        "locationName": null,
        "levelId": 0,
        "locationId": 0,
        "bookingMaxLengthTime": 0,
        "availableStartTime": "00:00:00",
        "availableEndTime": "00:00:00",
        "capacity": 0,
        "roomCalendarType": 0,
        "usingConferenceDevcie": false
      }
    ]
  },
  {
    "level": {
      "id": 0,
      "name": null
    },
    "rooms": [
      {
        "id": 0,
        "geoIdStr": null,
        "levelGeoIdStr": null,
        "geoCommunityId": null,
        "geoDrawingId": null,
        "resourceId": null,
        "name": null,
        "floorPlan": null,
        "floorPlanUrl": null,
        "resources": 0,
        "levelName": null,
        "locationName": null,
        "levelId": 0,
        "locationId": 0,
        "bookingMaxLengthTime": 0,
        "availableStartTime": "00:00:00",
        "availableEndTime": "00:00:00",
        "capacity": 0,
        "roomCalendarType": 0,
        "usingConferenceDevcie": false
      }
    ]
  }
]
```

The following table describes each item in the response.

|Response item | Description |
|----------|------------|
| **Level.Id** | Level Id, identifier of the floor that can be found in "Levels" table. |
| **Level.Name** | The floor/level string identifier. |
| **Room.Id** | The identifier of the room found in "Rooms" table. |
| **GeoIdStr** | TODO |
| **GeoCommunityId** | TODO |
| **geoDrawingId** | TODO |
| **resourceId** | TODO |
| **name** | TODO |
| **name** | TODO |
| **name** | TODO |
| **name** | TODO |
| **name** | TODO |
| **name** | TODO |
| **name** | TODO |
| **name** | TODO |
| **name** | TODO |
| **name** | TODO |

## Error and status codes

The following table lists the status and error codes related to this request.

| Status code | Meaning |
|--------|----------|
| 200 | Successful response |
| 400 | Bad request -- one or more of the parameters was rejected. |
| 500 | Internal Error -- A not handled exception thrown from backend |

## Usage Example

One of the examples of 

```html
<!DOCTYPE html>
<head>
<script src="https://code.jquery.com/jquery-2.1.1.min.js"></script>
<script>
var settings = {
  "async": true,
  "crossDomain": true,
  "url": "https://api.openweathermap.org/surfreport/25&days=1",
  "method": "GET"
}

$.ajax(settings).done(function (response) {
  console.log(response);
  $("#surfheight").append(response.surfreport.conditions);
});
</script>
</head>
<body>
<h2>Surf Height</h2>
<div id="surfheight"></div>
</body>
</html>
```

In this example, the `ajax` method from jQuery is used because it allows us to load a remote resource asynchronously.

In the request, you submit the authorization through a query string URL. The endpoint limits the days returned to 1 in order to increase the download speed.

For demonstration purposes, the response is assigned to the `response` argument of the `done` method, and then written out to the `surfheight` tag on the page.

We're just getting the surf height, but there's a lot of other data you could choose to display.