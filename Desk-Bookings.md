### Available Desks

Required parameters are date range and a locationId but we can also specify levelId and "Resource" values (Adjustable, Quiet, Monitor, Standing).  

We do some validations before returning the list.

First, we check the "BelongsToCompanies" table with the AccountId from the token and retrieve the organizations linked.
 
Then, we check "Locations" table to see if it has the locationId passed in the request and if it contains at least one of the organizations retrieved in previous step. 

If a levelId was passed, we also check "Levels" table for that id that at least one of the Location.Organization associated to that Id matches. 

If previous validation passes then we go to "Desks" table including "level" and find those that match the parameters specified. 

For each item of this list, we do one more verification to check if it hasn't been booked ('Booked' or 'CheckedIn') And we group the response by level.

### My Desk Bookings

When calling api/booking/myDeskBookings we only need to specify a date. Example; today 4/14/2020.

The table "DeskBookings" has an association to Account by "AccountId" property which we can find in the token claims. So, we use that and the date to filter the desk bookings that have these statuses; Booked, CheckedIn, UnknownResponse and Tentative. 





