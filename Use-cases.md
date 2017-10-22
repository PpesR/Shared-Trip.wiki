# Use cases 
(*- not confirmed by the client, but has expressed interest in it)
## Use case 1 EVENT CREATION SCREEN ([Issue](https://github.com/PpesR/Shared-Trip/issues/18)) [(View)](https://marvelapp.com/2c02ibd/screen/33811687)  
 ### Precondition: User is logged into the app and has it opened
 ### Primary actor: event creator (typical user)
 ### Main Success Scenario:
1. The user opens the event creation screen
2. User is presented with a description box and he/she fills it out.
3. User is then required to use a picture for the event.
4. The user is then required to give a short description of people the user would like to take part in the event.
5. After filling out the forms, user can create the event.
 ### Extensions:
[5a] Type of event
1) User can choose between a private and a public event
2) User can choose to get a quick invitation code.  

[6*a] Event deletion
1) Admin can delete the event if she so chooses.  

## Use case 2  USER SEARCHES FOR EVENT(S) ([Issue](https://github.com/PpesR/Shared-Trip/issues/19))([View, Event's info](https://github.com/PpesR/Shared-Trip/wiki/Application-designs#event-view))  
 ### Precondition: User has the application opened
 ### Primary actor: User who wishes to join an event
 ### Main Success scenario: 
1. User opens the search function.
2. User enters keywords for a desired event type and is given results.
3. User finds a fitting event. [(View)](https://marvelapp.com/2c02ibd/screen/33806631)  
4. User join it and waits for the admin to approve their request. [(View)](https://marvelapp.com/2c02ibd/screen/33806698)  
 ### Extensions:
[1a] Code
1) User joined the event via the quickjoin code  

[2a] Search result
1) User finds no results and proceeds to create his/her own event.  

 ## Use case 3 JOINING THE APPLICATION ([Issue (1)](https://github.com/PpesR/Shared-Trip/issues/8), [Issue (2)](https://github.com/PpesR/Shared-Trip/issues/7))[(View)](https://marvelapp.com/2c02ibd/screen/33812441)
 ### Precondition: User has a Facebook or Google+ account
 ### Primary actor: User who wishes to join the application
 ### Main Success scenario: 
1. User is greeted with an option to choose whether to use Facebook or Google+ for authentication.
2. User enters their credentials for Facebook/Google+.
3. User gains access to the application and to it's features.
 ### Extensions:
[3a] Failed login
1) User has entered the wrong information and is given an error.
2) User can continue to try to login again.  

## Use case 4 ACCEPTING USERS WHO WISH TO JOIN AN EVENT ([Issue](https://github.com/PpesR/Shared-Trip/issues/20)) [(View)](https://marvelapp.com/2c02ibd/screen/33823552)
 ### Precondition: User has an event setup and is waiting for people to join
 ### Primary actor: Event admin
 ### Main Success scenario: 
1. Admin is given a notification that another user wishes to join the event. [(View)](https://marvelapp.com/2c02ibd/screen/33819900)  
2. Admin can see the users rating and accept the user to the event.[(View)](https://marvelapp.com/2c02ibd/screen/33819955)  
 ### Extensions:
[1a] Quickinvite
1) When a user uses quickinvite admin is also presented a notification (for now)    

[2a] Admin permission
1) Admin can deny the wish to join the event.
2) If needed admin can kick users from event.
3) Admin can also ban users from ever joining the event again. [(View)](https://marvelapp.com/2c02ibd/screen/33821041)  

## Use case 5 EVENT MESSAGING ([Issue](https://github.com/PpesR/Shared-Trip/issues/21)) [(View)](https://marvelapp.com/2c02ibd/screen/33819954)  
 ### Precondition: Existing event with admin and other user(s)
 ### Primary actor: Event admin and participators
 ### Main Success scenario: 
1. Admin can message all the participators at once in a message box
2. Participators can also take part in the messaging.  

## Use case 6 RATING USERS ([Issue](https://github.com/PpesR/Shared-Trip/issues/22)) [(View)](https://marvelapp.com/2c02ibd/screen/33823970)  
 ### Precondition: Event has ended 
 ### Primary actor: Event admin and participators
 ### Main Success scenario: 
1. Admin can give ratings to participators which will other users know their experience.
2. Event participators can also rate other participators including the event admin.  

## Use case 7 LEAVING THE EVENT ([Issue](https://github.com/PpesR/Shared-Trip/issues/23))[(View)](https://marvelapp.com/2c02ibd/screen/33812539)
 ### Precondition: User is part of an event (including admin)
 ### Primary actor: Event admin and event participators
 ### Main Success scenario: 
1. User can choose to leave the event if necessary.
2. User can also block other participators.
 ### Extensions:
[1a] Admin rights
1) If the user leaving is an admin, user chooses another participator to become the new admin.  

## Use case 8 EXPLORATION VIEW ([Issue](https://github.com/PpesR/Shared-Trip/issues/12))([View](https://github.com/PpesR/Shared-Trip/wiki/Application-designs#exploration-view))[(Marvel link)](https://marvelapp.com/2c02ibd/screen/33806632)
 ### Precondition: User has entered authentication information
 ### Primary actor: Application user
 ### Main Success scenario: 
1. User taps on the sign in button.
2. User is greeted with exploration window, filled with random public events.
3. User proceeds to choose an event from the exploration window
 ### Extensions:
[2a] No activity
1) User is greeted with exploration window, with no events

[3a] Event creation
1) User proceeds to create his/her own event
## Use case 9 USER'S PROFILE VIEW ([Issue](https://github.com/PpesR/Shared-Trip/issues/25)) [(View)](https://marvelapp.com/2c02ibd/screen/33813247)
 ### Precondition: User has logged into the application
 ### Primary actor: Application user
 ### Main Success scenario: 
1. User taps on user own profile button.
2. User is greeted with profile window with user's name, short description, rating.  
3. \* Possibly user's profile picture.  
 ### Extensions:
[2a] No description and rating
1) User needs to set up a short description about themselves and join events to get ratings from other users.
## Use case 10 USER'S PROFILE INFO CHANGES ([Issue](https://github.com/PpesR/Shared-Trip/issues/26)) [(View)](https://marvelapp.com/2c02ibd/screen/33813247)
 ### Precondition: User has logged into the application and has opened the profile window
 ### Primary actor: Application user
 ### Main Success scenario: 
1. User taps on the change short description button.
2. User proceeds to change his/her description.  
3. \* Possibly user's profile picture changing. 
 ### Extensions:
[2a] No description 
1) User proceeds to setup description since there is no information.  

[3a*] Picture
1) Picture is taken from Google+ or Facebook account.  

## Use case 11 OTHER USER'S PROFILE INFO ([Issue](https://github.com/PpesR/Shared-Trip/issues/27)) [(View)](https://marvelapp.com/2c02ibd/screen/33822544)  
 ### Precondition: User has logged into the application and is in an event with atleast one other user.
 ### Primary actor: Application user
 ### Main Success scenario: 
1. User taps on the other user to see his/her profile.
2. User is greeted with a name, short description and a rating of that person.  
3. \* Possibly a profile picture. 
 ### Extensions:
[2a] No description 
1) User proceeds to setup description since there is no information.  

[2b] No rating
1) The other user might not have a rating since it's a new person joining the application.  

## Use case 12 USER SETTINGS ([Issue](https://github.com/PpesR/Shared-Trip/issues/28))[(View)](https://marvelapp.com/2c02ibd/screen/33813389)
 ### Precondition: User has logged into the application 
 ### Primary actor: Application user
 ### Main Success scenario: 
1. User taps on cogwheel to change settings.
2. User is greeted with a possibility to change notification sound and exclamation mark visibility which shows if there is any action (event join request, message etc.).
3. User can change notification volume and an exclamation mark on or off.  

## Use case 13 USER GETS NOTIFICATION WHEN USER JOINS EVENT/ MESSAGES ([Issue (1)](https://github.com/PpesR/Shared-Trip/issues/29), [Issue (2)](https://github.com/PpesR/Shared-Trip/issues/30)) [(View)](https://marvelapp.com/2c02ibd/screen/33821313)
 ### Precondition: User has an event / has joined an event
 ### Primary actor: Application user
 ### Main Success scenario: 
1. User gets a sound and an exclamation mark when they get a join request or their application gets accepted.