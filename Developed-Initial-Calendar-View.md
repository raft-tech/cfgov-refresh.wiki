Adds a route that renders the returning user landing view, a calendar displaying the user's transactions for the current month, with chronological navigation.

The cash flow event model has been updated with more robust IndexedDB persistence methods, and the cash flow store now creates individually editable copies of recurring events at their specified intervals upon saving. It includes business logic to prevent duplicate recurrences from being saved, and it also has an IDB compound index that enforces uniqueness and throws exceptions should all else fail.

I've also added several additional IDB indices that allow querying and sorting cash flow events based on fields other than date and ID.

![Screenshot 2020-02-05 22 15 36](https://user-images.githubusercontent.com/45372816/73950931-cbeb2380-48ca-11ea-843b-92dc2ee1f59f.png)

There is a basic form for adding income and expense events, but currently no interface for specifying recurrence rules. This is a somewhat more complicated feature that I plan to add this week. This particular form is just here for development purposes, but I'll be able to reuse most if not all of the field components on the actual forms we build for users.

![Screenshot 2020-02-10 07 59 26](https://user-images.githubusercontent.com/45372816/74152027-702ade00-4bdb-11ea-9c36-09557ccf115c.png)