# Welcome to the pebbles-calendar wiki!

The Calendar Service application for the Pebbles Microservice Ecosystem. Provides an API for viewing, editing, and adding to the calendar_curriculum, calendar_subtopic, and calendar_event tables.  Calendar events populate the calendar, while calendar curriculum and calendar subtopic are used as wrapper classes to allow you to alter the curriculum on the calendar without changing the actual curriculum.

### End Points
GET /calendars/curriculums
Gets all of the calendar_curriculum objects in the database.

GET /calendars/curriculums/{id}
Gets a single calendar_curriculum object with the specified ID.

GET /calendars/events
Gets all of the calendar_event objects in the database.

GET /calendars/events/{id}
Gets a single calendar_event object associated with the specified ID.

GET /calendars/subtopics
Gets all of the calendar_subtopic objects in the database.

GET /calendars/subtopics/{id}
Gets all of the subtopic objects associated with the specified ID.

POST /calendars/curriculums
Adds the calendar_curriculum object in the request body to the database.

POST /calendars/events
Adds the calendar_event object in the request body to the database.

POST /calendars/subtopics
Adds the subtopic object in the request body to the database.

PUT /calendars/curriculums
Checks if the calendar_curriculum object in the request body relates to a calendar_curriculum object in the database, and if it does it updates the database object with the fields from the request body object. Else it returns an HTTP status code of 404.

PUT /calendars/events
Checks if the calendar_event object in the request body relates to a calendar_event object in the database, and if it does it updates the database object with the fields from the request body object. Else it returns an HTTP status code of 404.

PUT /calendars/subtopics
Checks if the calendar_subtopic object in the request body relates to a calendar_subtopic object in the database, and if it does it updates the database object with the fields from the request body object. Else it returns an HTTP status code of 404.

![ERD](https://docs.google.com/drawings/d/e/2PACX-1vSKL45_5PzN9v8EZsh_Pzb__q6U_Cn8nDAoLNP1ZJh2xKrD7vLHdQEd69syjCg3k-EX08qvTsdJD0J6/pub?w=960&h=720)