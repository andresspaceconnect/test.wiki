Having a RoomId and a range of time is enough to make a booking.

When calling our endpoint, we check again our "Visible Rooms" in our Database context for the account found in the claims of the token received. We filter one of them, matching RoomId. 

We know that the room is still visible in our DB but we also need to check Exchange Service (MES) to know if it's still free. Another user might have booked it one second earlier. 

If it's not a recurring meeting, we then call method BookCalendarResource that uses MES to save the appointment. And then, we save a record of the booking in our own DB.


If it is a recurring meeting,  we call a different method (BookRecurringCalendarResource) with different logic to set recurrence properties, but at the end it's the same MES who we call to save the appointment. This time we don't save any records in our DB.

