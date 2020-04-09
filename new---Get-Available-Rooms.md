To get all available rooms we need to pass at least a range of datetime values to the endpoint. 

we call a method "getVisibleRooms"

Get visible Rooms > 

This method retrieves the account Id using the claims of the token passed in the request using System.Security.Principal library.

With the "Account Id" we call our Database to retrieve the locations that match that account (customers).

We also retrieve from our Database the Rooms that contain levels that contain these previous locations.

Now that we have the visible rooms we call the exchange service to retrieve all the booking that were made during the range of time specified and where the 