The Choctaw_Event class (full-name: `ChoctawNation\Events\Choctaw_Event`) is constructed with the ACF Group (`get_field('event_details')`) and the event post ID.

Although the API should be clear from the public functions, there are a few things to note:

1. `set_the_venue()` checks if the `choctaw-events-venue` taxonomy exists, and sets the `venue` property to a new instance of an Event_Venue class (`ChoctawNation\Events\Event_Venue`).
2. The `*_add_to_calendar_button()` functions echo a `<button role="button" data-event-start='' data-event-end=''>`. The Event start & End dates must be set to unix time strings (php: `Y-m-d\TH:i:s.uP`).