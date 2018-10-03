# Welcome to the pebbles-calendar wiki!

The Calendar Service application for the Pebbles Microservice Ecosystem. Provides an API for viewing, editing, and adding to the calendar_event tables.  Calendar events populate the calendar.

### End Points
GET /calendars/event
Gets all of the calendar_event objects in the database.

GET /calendars/event/custom
Gets all of the custom calendar events in the database.

GET /calendars/events/{id}
Gets a single calendar_event object associated with the specified ID.

GET /calendars/event/trainer/{id}
Gets a list of calendar events associated with the trainer id.

POST /calendars/events
Adds the list of calendar event objects in the request body to the database.

POST /calendars/subtopics
Adds the subtopic object in the request body to the database.

PUT /calendars/events
Checks if the calendar_event object in the request body relates to a calendar_event object in the database, and if it does it updates the database object with the fields from the request body object. Else it returns an HTTP status code of 404.

![ERD](https://docs.google.com/drawings/d/e/2PACX-1vSMgaAp3NQNb1wphNHaCeAQ3DaOq-ZpPfv_cxzrrZIHupJhKY3bjI0YZkiNVoc-ZeIFksHgrlTt6Uwa/pub?w=1116&h=902)