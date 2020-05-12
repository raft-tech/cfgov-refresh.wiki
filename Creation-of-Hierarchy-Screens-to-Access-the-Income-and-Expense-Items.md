This reshuffles the UI to look and work closer to the wireframe I've been working off of:

<img width="943" alt="Screenshot 2020-03-19 14 17 34" src="https://user-images.githubusercontent.com/45372816/77100669-6bccbe80-69ec-11ea-9bbf-9f85d73417fb.png">

I've also developed a touch-friendly list item component for use in the transaction details list. I'm still working on making it more accessible for people with motor and visual problems, because I anticipate that being a feedback item from CFPB eventually. Eventually I think I'll just make it slide open when it's tapped or long pressed. I'm open to suggestions.

The calendar view is now navigated in 1 week increments, and the details list shows all the transactions for that particular week.

When edited, recurring events now pop a dialog asking the user if they want to update the total of all future recurrences too, or just the event they're currently editing.

![week-ui-demo](https://user-images.githubusercontent.com/45372816/77101084-180ea500-69ed-11ea-91de-03cb5a7a54c4.gif)

This is up on staging to demo interactively: https://cfgov-refresh-staging.herokuapp.com/mmt-my-money-calendar/calendar

