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
| **floorPlan** | TODO |
| **floorPlanUrl** | TODO |
| **resources** | TODO |
| **levelName** | TODO |
| **locationName** | TODO |
| **levelId** | TODO |
| **locationId** | TODO |
| **bookingMaxLengthTime** | TODO |
| **availableStartTime** | TODO |
| **availableEndTime** | TODO |
| **capacity** | TODO |
| **roomCalendarType** | TODO |
| **usingConferenceDevcie** | TODO |

## Error and status codes

The following table lists the status and error codes related to this request.

| Status code | Meaning |
|--------|----------|
| 200 | Successful response |
| 400 | Bad request -- one or more of the parameters was rejected. |
| 500 | Internal Error -- A not handled exception thrown from backend |

## Usage Example

One of the examples where we use this endpoint is to display the rooms available to be booked from our Outlook Addin 

![Get Available Rooms](https://spaceconnect-my.sharepoint.com/:i:/r/personal/andres_spaceconnect_co/Documents/SpaceConnect%20-%20Images/GetAvailableRoomsResponse.png?csf=1&web=1&e=RwnCxY)
