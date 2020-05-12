This adds a user-facing cash flow event creation form interface with category selection and input validation.

Category selection UI - input/expense is selected using a tabbed UI at the top. User then drills down through categories and subcategories. When a category with no subcategories is selected, the user is presented with a form.

![Screenshot 2020-03-02 15 40 10](https://user-images.githubusercontent.com/45372816/75715959-52154280-5c9c-11ea-9db7-4326c2b8adc7.png)


I've also added dialogs that pop when the user tries to delete an event:

<img width="400" alt="Screenshot 2020-02-28 13 43 26" src="https://user-images.githubusercontent.com/45372816/75715670-cac7cf00-5c9b-11ea-8565-8c7fb09a57cd.png">

The event creation form conforms to CFPB's design standards for field labels and validation feedback:

<img width="299" alt="Screenshot 2020-03-02 12 37 16" src="https://user-images.githubusercontent.com/45372816/75714496-d4503780-5c99-11ea-8ca8-e37914f218cc.png">


Here's a quick demo of the new event creation flow, as well as deleting an event and all of its future recurrences:
![forms-demo](https://user-images.githubusercontent.com/45372816/75714006-e67da600-5c98-11ea-8ad8-bac68170c85e.gif)