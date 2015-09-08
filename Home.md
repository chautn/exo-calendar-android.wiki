Hi,  
Time is running out for my first challenge and I'll spare myself on September 2.  
In this page I'd like to sum up the work-done, give some screen shots and hints to test, list out the big requirement items that not done.  
I'd also want to share my concerns about the app architecture / some code pattern that I worried about but took no action yet.  

## The work-done
* App architecture : is built around a Retrofit interface, a singleton ExoCalendarConnector and some Json-parsable data models.
* UI : a calendar manage activity, a Day view, a Week view.
* Functions : CRUD of calendar, event, task.  

## How to test it
* A login module is missing so the server and credentials are hard-coded. I tested it against a localhost server (10.0.2.2 as known by the virtual device), user john. You might want to edit the code at [ExoCalendarApp.java](https://github.com/chautn/exo-calendar-android/blob/master/app/src/main/java/org/exoplatform/android/calendar/ExoCalendarApp.java) to test against a remote server (running Platform 4.2.x instance).  
* [Week view](https://drive.google.com/file/d/0B024ygfp3tQrX1ZmRUM3cEFwbzA/view?usp=sharing)  
:+1: click on the day card to view that day.
* [Day view](https://drive.google.com/file/d/0B024ygfp3tQrbFRXZ0xsSEg4OEU/view?usp=sharing)  
:+1: click on an item to view its details.
* [Manage calendars](https://drive.google.com/file/d/0B024ygfp3tQrRURnSUphcVFnYkU/view?usp=sharing)  
:+1: click on an item to edit it.  

## Incomplete  
Yes there are many (big) things to do, here are just a few things in my head at the moment:
* "All day" and recurrent event.  
* Category.  
* Participant and delegation.  
* Attachment.  
* Timezone setting.  
* Phone reminder.  
* So many others.  

## Some tech concerns  
* Basic Retrofit download-then-callback pattern is not safe, probably bugs will be produced when callers are gone when the download completes. Seem I need something like EventBus or Otto to at least prevent crashes.  
* The data paging (offset) is not safe too. For instance, if data update (client/server) happens during the download, it easily leads to error like duplicate items in the client data set.  
* Missing a data manager in the background makes the programming awkward : UI and data handle are mixed into activities and adapters, must check null everywhere, must wait and depend on download result because having no cache/offline data, etc..  

## Some issues of the Calendar Rest API (4.2.0)  
I list several issues [here](https://jira.exoplatform.org/browse/DOC-3719).