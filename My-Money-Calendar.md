Progress of the My Money Calendar Tool
## [Setup Initial Architecture of the Tool](https://github.com/raft-tech/cfgov-refresh/wiki/Set-up-initial-architecture-of-the-calendar)
   - Added react router library and setup initial routes.
   - Added skeletal structure of Mobx store for state management.
   - Added Workbox dependencies for the creation service workers to support offline capability.
   - Created Manifest file to support the PWA.
   - Added IndexedDB library to be used to persist data locally.
   - Configured Webpack config as prescribed for use with the CFPB cfgov-refresh system.
   - Created cashflow event models
   - Created seed data and functions to seed and clear data
   - Created initial interface and styles

## [Development of Initial Calendar](https://github.com/raft-tech/cfgov-refresh/wiki/Development-of-Initial-Calendar-View)
   - Enabled local IndexDB to load data to the state
   - added indices into IndexDB to enable querying based on selected criteria
   - Added functionality behind initial Calendar view interface including:
     - ability to display current, future and past months, days and dates
     - ability to add, edit and delete events in the db
     - buttons to navigate between months
   - improved styling based on feedback from design team
  
## [Creation of Income and Expense Transaction Forms](https://github.com/raft-tech/cfgov-refresh/wiki/Creation-of-Income-and-Expense-Transaction-Forms)
   - Developed generic _category input screen_ for use with incomes and expenses.
   - Integrated forms with the add and edit functions.
   - Developed recurrence rules algorithms.
   - Added confirmation modals.
   - Created drill-down screens and navigation to the appropriate category input screen.

## [Creation of Hierarchy Screens to Access the Income and Expense Items](https://github.com/raft-tech/cfgov-refresh/wiki/Creation-of-Hierarchy-Screens-to-Access-the-Income-and-Expense-Items)
## [Development of Strategies Algorithms](https://github.com/raft-tech/cfgov-refresh/wiki/Development-of-Strategies-Algorithm)