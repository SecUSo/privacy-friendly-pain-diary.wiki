On this page, you can find some background information about how this app is implemented.

### Dependencies
* **Material Calendar View**: https://github.com/prolificinteractive/material-calendarview<br/>
Calendar View in which specific days can be highlighted (see classes _.activities.MainActivity_ and _.helpers.EventDecorator_). Used for the calendar which is used as the main view of the app.
* **Glide**: https://github.com/bumptech/glide<br/>
Image caching library. Used for loading a Bitmap image inside the class _.activities.DiaryEntryActivity_. (This is done to prevent a drawing cache error as a result of a too large size.)

### Database
The app uses an SQLite database. The package _database.entities.impl_ contains all entity classes whose objects can be persisted to the database. All of these classes inherit from the common superclass _AbstractPersistentObject_, which provides an object ID field. Every entity class has a corresponding database table. The create statement for that table can be found in the field _TABLE_CREATE_. The class _DBService_ provides methods for storing, updating, retrieving and deleting objects of entity classes.