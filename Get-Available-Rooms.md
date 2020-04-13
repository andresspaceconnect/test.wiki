To get all available rooms we need to pass at least a range of start and end time values to the endpoint. 

We get the account Id using the claims of the token passed in the request using System.Security.Principal library.

An "Account" is what links a user to an organization, example; andres@spaceconnet.co

At what point do we store account information in our DB? Explain here______________

With the "Account Id" we call our Database to retrieve the locations associated to this account.

We then call our Database again to retrieve the Rooms that contain levels that contain these previous locations.

Now, we retrieve the exchange service.

 [How to retrieve the Exchange Service (EWS)](https://github.com/andresspaceconnect/test/wiki/Retrieve-Exchange-Service)

Now that we have the visible rooms we call the exchange service to retrieve all the booking that were made from the start time specified until 24 hours later and where the RoomResourceIds match.

What is a RoomResourceId? How do we insert that in DB? Explain here_________

Once we have these bookings we filter only those who are "available" for the requested time frame and return the result.