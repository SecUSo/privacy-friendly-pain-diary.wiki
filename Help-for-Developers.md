On this page, you can find some background information about how this app is implemented.

### Database
The app uses an SQLite database. The package _.database.entities.impl_ contains all entity classes whose objects can be persisted to the database. All of these classes inherit from the common superclass **AbstractPersistentObject**, which provides an object ID field. Every entity class has a corresponding database table. The create statement for that table can be found in the field _TABLE_CREATE_. The class **DBService** provides methods for storing, updating, retrieving and deleting objects of entity classes.<br/>
The app has the following entity classes:
* **User**: An instance of this class represents a user, i.e. a person that is using the app. A user is characterized by his first and last name, date of birth and gender. However, none of that information is required (fields might be <code>null</code>).
* **DiaryEntry**: Instances of this class represent pain diary entries made by a user. A diary entry is identified by its date. There can only be ony entry per day. It holds information entered by the user such as his condition and additional notes. Every diary entry contains a pain description that encapsulates information about the pain the user is experiencing. Furthermore, a set of drug intakes is associated with each diary entry. Each of these objects encapsulates information about a specific drug taken in by the user (i.e. the quantity taken at different times of day). Since users are not required to enter any information, some of the fields might be <code>null</code>.
* **PainDescription**: Instances of this class encapsulate information about the pain a user is experiencing, i.e. the intensity, nature (qualities) and times of the pain, as well as the affected body regions. Since users are not required to enter any information, some of the fields might contain empty sets or be <code>null</code>.<br/>
The enum sets _bodyRegions_, _painQualities_ and _timesOfPain_ are stored in the database as strings in which the values are separated by commas. The class **DBService** has private methods to convert an enum set to string and vice versa.  
* **DrugIntake**: Instances of this class store in which quantity a specific drug is taken in by the user at different times of day. Every drug intake is associated with a diary entry.
* **Drug**: Instances of this class represent pharmaceutical drugs. A drug is characterized by its name and dose. There should only be one drug for each combination of name and dose in the database.<br/>

### Activities
Every activity is responsible for performing one logical task (or a group of logically related tasks), controlling one view. All activities that can be accessed from the navigation drawer inherit from the parent activity **BaseActivity**.
The following activities play an important role:
* **TutorialActivity**: Responsible for displaying the tutorial. Ensures that the tutorial is only started at the app's first launch. At the end of the tutorial, the **UserDetailsActivity** is launched.
* **UserDetailsActivity**: Lets the user enter user details (name, date of birth, gender). Stores and retrieves the user object from the database.
* **MainActivity**: Responsible for displaying the calendar on the app's main page. Days for which a diary entry exists are highlighted in that calendar. Launches the **DiaryEntryActivity** if the user wants to create a new diary entry. Also let the user view a diary entry by opening an AlertDialog.
* **DiaryEntryActivity**: This is the most complex activity. It lets the user create a new diary entry in seven steps or edit existing diary entries. The field _edit_ indicates whether a new entry is being made or an existing one is being updated. Each of the seven steps has a separate view associated with it. The views are contained in a view pager. When the user selects a view, the data on this view (= slide) has to be set. View X is initialized by calling the method setDataOnSlideX().<br/>
Since the user should be able to change the orientation of the screen without all the data he previously entered being lost, an instance of the class **RetainedFragment** is created in the method onSaveInstanceState(...). It is retained across configuration changes (e.g. screen orientation changes) and contains a diary entry object encapsulating all the data that the user has already entered and which has not yet been stored to the database. The activity's fields are then re-populated with the data from the fragment in the onCreate(...) method.
* **ExportPDFActivity**
* **SettingsActivity**

### Dependencies
* **Material Calendar View**: https://github.com/prolificinteractive/material-calendarview<br/>
Calendar View in which specific days can be highlighted (see classes _.activities.MainActivity_ and _.helpers.EventDecorator_). Used for the calendar which is used as the main view of the app.
* **Glide**: https://github.com/bumptech/glide<br/>
Image caching library. Used for loading a Bitmap image inside the class _.activities.DiaryEntryActivity_. (This is done to prevent a drawing cache error as a result of a too large size.)