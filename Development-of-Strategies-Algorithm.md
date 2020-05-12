This adds the last major missing piece of functionality to the application - analysis of the user's transactions and the suggestion of strategies for improving their cash flow based on predefined criteria.

There are 2 different types of recommendations: Strategies, and Fix It Strategies. They follow different sets of rules:

## Strategies

Strategies are displayed based on the existence of expenses in categories to which the strategies pertain. If the user has even one expense in a category with a strategy, that strategy is displayed. They have brief suggestions and most have off-site informational links that open in a new tab.

+ The store analyzes the entire dataset that the user has entered when considering which strategies to recommend.
+ The store reduces the set of transactions into a unique (deduplicated) list of transaction categories.
+ Those transaction categories are matched against categories that have a `strategy` property. Any and all matching strategies are returned and displayed in the UI.

A couple strategies centered around savings and healthcare expenses will show up in the opposite case - e.g. if the user has no record of putting money into emergency savings, they'll get a strategy recommending that they start putting some money away each time they get paid.

![cfpb-strategies](https://user-images.githubusercontent.com/45372816/78833232-84f8d780-79ba-11ea-9cbf-697d5177b24d.gif)


## Fix It Strategies

Fix-it strategies are actionable within the app. They have buttons that take the user to the expense that triggered them, allowing them to edit that expense according to the strategy's advice.

+ Fix-it strategies are only accessible to the user if they end the week with a negative balance. A call to action button will display in the calendar's details section above the list of transactions if this happens, allowing them to view the strategies.
+ Only the transactions in the currently selected week are analyzed at a time
+ A more complex set of criteria is used to select a max of 3 Fix It strategies to display to the user:
  + If the user has one or more housing expenses (rent or mortgage payments) in the selected week, the largest one is selected, and a corresponding strategy is returned
  + The user's largest regularly billed expense of that week is found and matched against a list of categories. If it matches, the corresponding strategy is returned.
  + The user's largest ad-hoc expense (an expense that doesn't have a fixed, recurring bill associated with it) is found and matched against a list of categories. If it matches one, the corresponding strategy is returned.

There can be anywhere from 0 to 3 Fix It strategies displayed.

Demo of moving a student loan payment to earlier in the month. Balance goes from -$100 to $0 at the end of the week. Not great, but better.

![cfpb-fix-it-strategies](https://user-images.githubusercontent.com/45372816/78833286-9cd05b80-79ba-11ea-9be2-b98044559082.gif)


## Staging

This is available up on the Heroku staging server: https://cfgov-refresh-staging.herokuapp.com/mmt-my-money-calendar/calendar

I'll push this to a CFPB dev server once I merge. Things are slow there right now, and I still have a server all to myself for the main `my-money-calendar` branch.