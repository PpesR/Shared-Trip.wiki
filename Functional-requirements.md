# Functional requirements  
The system has two roles: creator and searcher. Users means creators and searchers combined.  
1. The creator should be able to create events ([Use Case #1](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-1-event-creation-screen-issue-view))  
    * The event should have the following information about the trip:
        * Photo of the location
        * Short description
        * Preferences for travelling partners (e.g vegan, smoker, with children)
2. The creator should be able to choose whether they approve a searcher.  ([Use Case #4](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-4-accepting-users-who-wish-to-join-an-event-issue-view))  
    * The event creator has multiple buttons to choose from (ban/decline/accept)
         * The admin can clicks on the accept button and gets an extra traveller in their trip 
3. The creator should be able to give a rating to the searcher after a trip.  ([Use Case #6](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-6-rating-users-issue-view))  
    * So others could see how trustworthy the searcher is.
4. (Nice to have) The creator should be able to give away owner rights of the event to another user.  ([Use Case #7](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-7-leaving-the-event-issueview))  
    * The creator chooses a tripper who will become the new owner
5. The creator should be able to delete searchers from the event.  ([Use Case #4](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-4-accepting-users-who-wish-to-join-an-event-issue-view))  
    * There has to be a reasonable amount of time until the trip.
6. The creator should be able to block searchers from the event. ([Use Case #4](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-4-accepting-users-who-wish-to-join-an-event-issue-view))  
    * Different from deleting because blocking would disallow further joining requests by the searcher.  
7. The creator should be able to make a private event.  ([Use Case #1](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-1-event-creation-screen-issue-view))  
    * The private event would have a special code that could be distributed.  
    * Searchers with the join the event using the code.  
    * If the necessary amount of travellers isn't reached the creator has the option to make the event public.  
8. The creator should be able to chat with other people in the event.  ([Use Case #5](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-5-event-messaging-issue-view))  
    * The creator can chat with other people and vice versa, reasons might be:
        * needing to leave  
        * have a friend that could join 
        * getting to know fellow trippers  
9. (Nice to have) The creator should be able to delete the event at any given time.  ([Use Case #1](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-1-event-creation-screen-issue-view))  
    * Life is changing so a trip planned months ago could be a no-go 
        * To protect trippers the "any given time" could be switched into a certain time (for example: a day, a week)  
10. The searcher should be able to explore currently available trips.  ([Use Case #2](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-2--user-searches-for-events-issueview-events-info))  ([Use Case #8](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-8-exploration-view-issueviewmarvel-link))
    * There would be a list mode and a swiping mode.
        * In list mode the searcher would see trips fitting to their filters in a list.
        * In swiping mode the searcher would see trips fitting to their filters and then swiping to left or right, depending on whether they're interested or not.
11. The searcher should be able to apply to a trip. ([Use Case #2](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-2--user-searches-for-events-issueview-events-info))    
    * Possible to apply to multiple trips.
        * Have to be on different dates.
12. The searcher should be able to leave the travelling group.  ([Use Case #7](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-7-leaving-the-event-issueview))  
    * With a reasonable amount of time before the trip so the creator could look for a new searcher.
13. The searcher should be able to give a rating to the creator. ([Use Case #6](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-6-rating-users-issue-view))  
    * So others could see how trustworthy the creator is. 
14. The searcher should be able to chat with other people in the event. ([Use Case #5](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-5-event-messaging-issue-view))  
    * The searcher can chat with other people, reasons might be:
        * needing to leave  
        * have a friend that could join 
        * getting to know fellow trippers 
15. The users should be able to log in using their Facebook or Google+ account.  ([Use Case #3](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-3-joining-the-application-issue-1-issue-2view))  
    * There's an option to log in with either Facebook or Google+  
        * there aren't any other login abd registration options  
        * protects us from robots, as they have to go through authentication  
        * saves our resources  
16. User should have a profile window. ([Use Case #9](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-9-users-profile-view-issue-view)) ([Use Case #10](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-10-users-profile-info-changes-issue-view)) ([Use Case #11](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-11-other-users-profile-info-issue-view))
    * Users have a name, short description and a rating on their profiles.
        * Possibly a picture aswell \*.
    * Users should be able to see other users profile aswell when they are in the same event.
        * Or wishing to accept/deny an user to their event.
    * Users should be able to edit their own name and short description.
        * Possibly a picture aswell \*.
17. Users should be able to access settings in the application. ([Use Case #12](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-12-user-settings-issueview))
    * Users can change the notification sound and exclamation mark visibility which shows if there is any action (event join request, message etc.).
        * Users can change the sound volume and exclamation mark visibility by turning it on or off.
18. User should get notifications upon events. ([Use Case #13](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-13-user-gets-notification-when-user-joins-event-messages-issue-1-issue-2-view))
    * Users get notification with sound and exclamation mark when event happens.
        * Events such as event join request/ event message/ user gets rated.
