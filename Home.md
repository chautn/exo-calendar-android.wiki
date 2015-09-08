Hi,  
Time is running out for my first challenge and I'll spare myself on September 2.  
In this page I'd like to sum up the work-done, give some screen shots and hints to test, list out the big requirement items that not done.  
I'd also want to share my concerns about the app architecture / some code pattern that I worried about but took no action yet.  

## The work-done
* App architecture : is built around a Retrofit interface, a singleton ExoCalendarConnector and some Json-parsable data models.
* UI : a calendar manage activity, a Day view, a Week view.
* Functions : CRUD of calendar, event, task.  

## How to test it
* A login module is missing so the server and credentials are hard-coded. I tested it against a localhost server (10.0.2.2 as known by the virtual device), user john. You might want to edit the code at [ExoCalendarApp](https://github.com/chautn/exo-calendar-android/blob/master/app/src/main/java/org/exoplatform/android/calendar/ExoCalendarApp.java) to test against a remote server (running Platform 4.2.x instance).  
* [Week view](https://drive.google.com/file/d/0B024ygfp3tQrX1ZmRUM3cEFwbzA/view?usp=sharing)  
:+1: click on the day card to view that day.
* [Day view](https://drive.google.com/file/d/0B024ygfp3tQrbFRXZ0xsSEg4OEU/view?usp=sharing)  
:+1: click on an item to view its details.
* [Manage calendars](https://drive.google.com/file/d/0B024ygfp3tQrRURnSUphcVFnYkU/view?usp=sharing)  
:+1: click on an item to edit it.
