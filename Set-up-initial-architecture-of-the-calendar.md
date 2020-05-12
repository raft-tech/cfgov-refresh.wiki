This PR adds a basic calendar interface with the ability to display the user's transactions (`CashFlowEvent` instances) and tabulate daily running balances. 

It includes seed data to bootstrap the calendar, and when `NODE_ENV === 'development'`, it displays buttons in the UI to easily seed and clear randomly spaced cash flow events. 

Significant changes were made to the `CashFlowEvent` model's IndexedDB persistence code and its computed properties, and I also added several new IDB indices that can be used in queries and sorting. 

The store that presents the cash flow events to the UI handles creating individually editable recurrences of events that have recurrence rules. It uses a Set of string ID's for each event it contains to avoid creating duplicates. The underlying IndexedDB store also has a compound index with the `unique:` flag set to true, which will throw an error should the store attempt to insert a duplicate recurrence of an event.

![Screenshot 2020-02-05 22 15 36](https://user-images.githubusercontent.com/45372816/73902845-1e91f480-4865-11ea-980c-e33490a80a10.png)
