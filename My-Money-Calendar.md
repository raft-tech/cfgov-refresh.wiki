Progress of the My Money Calendar Tool
## Setup Initial Architecture of the Tool
   - Added react router library and setup initial routes.
   - Added skeletal structure of Mobx store for state management.
   - Added Workbox dependencies for the creation service workers to support offline capability.
   - Created Manifest file to support the PWA.
   - Added IndexedDB library to be used to persist data locally.
   - Configured Webpack config as prescribed for use with the CFPB cfgov-refresh system.
   - Created cashflow event models
   - Created seed data and functions to seed and clear data
   - Created initial interface and styles
<p align="center"><img width="200" src="https://user-images.githubusercontent.com/45372816/73950931-cbeb2380-48ca-11ea-843b-92dc2ee1f59f.png">
</p>

## Development of Display Functionality
 - Added functionality behind initial Monthly Calendar block including:
     - ability to display current, future and past months, days and dates
     - buttons to navigate between months
     - Enabled local IndexDB to load data to the state
     - added indices into IndexDB to enable querying based on selected criteria
 - Developed basic interface for Weekly calendar block including:
     - display of week with calculated beginning and ending balances for the week
     - buttons to navigate between weeks
     - display area for income and expense transactions
     - buttons for _delete_ and _edit_ functionality
  - improved styling based on feedback from design team

## Development of Add, Edit and Delete Functionality
   - Developed _add_, _edit_ and _delete_ functions.
   - Developed recurrence rules algorithms.
   - Developed generic _category input screen_ for use with incomes and expenses.
   - Created drill-down screens and navigation to the appropriate category input screen.
<p align="center">
<img width="300" alt="Screenshot 2020-03-19 14 17 34" src="https://user-images.githubusercontent.com/45372816/77100669-6bccbe80-69ec-11ea-9bbf-9f85d73417fb.png">
</p>
<p align="center">
<kbd>
<img width="200" src="https://user-images.githubusercontent.com/45372816/75715959-52154280-5c9c-11ea-9db7-4326c2b8adc7.png">
</kbd>
</p>

  
   - Integrated add function into appropriate UI screens.

<p align="center">
<kbd>
<img width="200" src="https://user-images.githubusercontent.com/45372816/75714006-e67da600-5c98-11ea-8ad8-bac68170c85e.gif">
</kbp>
</p>

 - Integrated edit and delete functions into appropriate UI screens.
<p align="center">
<kbd>
<img width="200" src="https://user-images.githubusercontent.com/45372816/77101084-180ea500-69ed-11ea-91de-03cb5a7a54c4.gif">
</kbd>
</p>


 - Added confirmation modals.
<p align="center">
<kbd><img width="200" alt="Screenshot 2020-02-28 13 43 26" src="https://user-images.githubusercontent.com/45372816/75715670-cac7cf00-5c9b-11ea-8565-8c7fb09a57cd.png">
</kbd>
</p>
  - Add constraint feedback.
<p align="center">
<kbd>
<img width="200" src="https://user-images.githubusercontent.com/45372816/75714496-d4503780-5c99-11ea-8ca8-e37914f218cc.png">
</kbd>
</p>


## Development of Strategies Algorithms
   - Developed logic and UI for displaying general _Strategies_
General strategies are suggested ways to improve a user's cashflow.  These suggestions are displayed based on the income or expense categories that a user selects.  Most include a link to an external resource.
<p align="center">
<kbd>
<img width="200" src="https://user-images.githubusercontent.com/45372816/78833232-84f8d780-79ba-11ea-9cbf-697d5177b24d.gif">
</kbd>
</p>

   - Developed logic and UI for displaying _Fix It Strategies_
The _Fix It_ strategies call-to-action button appears when a user's week-ending balance is negative.  A set of logic determines which personalized strategies appear which give the user some suggestions to improve their cashflow.  These suggestions can be tested out within the application.
<p align="center">
<kbd>
<img width="200" src="https://user-images.githubusercontent.com/45372816/78833286-9cd05b80-79ba-11ea-9be2-b98044559082.gif">
</kbd>
</p>