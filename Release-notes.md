# Release notes  
## Fourth iteration  
**New**  
* Creating an event has been changed
  * removed tickboxes
  * adding images works with optional cropping
* Logging in using Google+  
* You can now see participators under events
* Admin rights can be given away right from the details view  
* Added taken VS total spot counts (e.g. 3/5)
* Lots of fragmentising, reformatting and cleaning up (optimisation) 
* Chat implementation - IM and notifications
* Browse events search bar has been made bigger
* Search is now a separate Activity/window and relies on API
* People can't be banned from events anymore (client's wish)
* Instead they can be rejected and then reapply 
* Reworked the joining system 
* Leaving events made possible
* Cancelling your own join request is possible
* Your status in the event (admin/pending/participating...) is now visible
* Accepting and rejecting users now works in two ways
 * when there's 1 request, a dialog box opens
 * when there's more, a whole new Activity/View opens
* Pending request badges now look snazzier
* Added lots of icons
* You can now see the newest events on main page in a separate section
* Only those that have not ended are shown on the main page
* Search allows to see everything
* A separate view for Facebook friends' events is now present
* You can see other people's profiles
* Rating users can be done from the small star icon in the main header
* Users' rating sums are now visible in the profile
* Various layout tweaks

**Known bugs**  
* There's no warning when trying to create an event with end date before start date (event does not get created)
* Closing and reopening the application makes the orange bubble go to the first option by default, although another view is shown
* Start/end _time_ cannot be set
* Header still looks mighty bad

## Third iteration  
**Current features**
* Logging in using Facebook  
* Create a new event (with a random default picture)  
* See the event that was created  
* Join an event  
* Accept or refuse a tripper (admin)  
* New designs  
* Search function  
* Possible to move around using the navigation bar  

**Known bugs**  
* Navigation bar sometimes doesn't change the colour to orange when changing views
* Devices using API 24 crash when requesting to join an event (the request goes through)
* End date can be set before start date when creating an event

## Second iteration  
**Current features**  
* ~~The user can log in using Google+ authentication~~  

**Known bugs**  
* Application does not move to another view after pressing sign in  