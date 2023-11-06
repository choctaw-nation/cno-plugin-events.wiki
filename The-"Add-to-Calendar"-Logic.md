Written in Typescript and OOP, it should be a pretty similar interface as the ACF classes written in PHP.

This logic is registered as `choctaw-events-add-to-calendar` when the plugin is loaded, and while it is already enqueued in `single-choctaw-events.php`, it could be enqueued anywhere if you need the logic somewhere outside of the singles. 

```php
wp_enqueue_script('choctaw-events-add-to-calendar');
```

Since you'll need to modify/extend/rebuild the Typescript files (could also be vanilla JS to remove the need for compile step), here's an overview of the two classes that power the logic:


## class-event-constructor.ts

- Essentially, this parent class handles getting all of the Event's data from the DOM and logs any errors to the console.
- **This class only interacts with the DOM.**
- The default event duration is set to an hour (in milliseconds).

## class-add-to-calendar.ts

- Inheriting the `event` property from its parent, this class handles all of the logic for creating the .ics file. It also calls the "addEventListener" on the button.
- You probably won't need to make any edits to this class, unless you want to change the error message or you *really* need to mess with the data in the ICS file.

> Dev Note: KJ here. I realize that having the `AddToCalendar` class handle the "onClick" method doesn't follow strict MVC architecture, and that it would be a very simple fix with the publisher-subscriber method...but I'm not going to fix this at the time of writing this doc. Personally, I think it's a little cleaner to think of the `EventConstructor` as a class that gets all the data from the DOM and the `AddToCalendar` class as the "view" class that handles all the user-interaction logic.

