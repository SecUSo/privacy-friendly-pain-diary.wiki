On this page, you can find some background information about how this app is implemented.

### Dependencies
* **Material Calendar View**: https://github.com/prolificinteractive/material-calendarview<br/>
Calendar View in which specific days can be highlighted (see classes _.activities.MainActivity_ and _.helpers.EventDecorator_). Used for the calendar which is used as the main view of the app.
* **Glide**: https://github.com/bumptech/glide<br/>
Image caching library. Used for loading a Bitmap image inside the class _.activities.DiaryEntryActivity_. (This is done to prevent a drawing cache error as a result of a too large size.)

