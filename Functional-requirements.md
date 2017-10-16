# Functional requirements  
The system has two roles: creator and searcher. Users means creators and searchers combined.  
1. The creator should be able to create events ([Use Case #1](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-1-event-creation-screen-issue))  
    * The event should have the following information about the trip:
        * Photo of the location
        * Short description
        * Preferences for travelling partners (e.g vegan, smoker, with children)
2. The creator should be able to choose whether they approve a searcher.  ([Use Case #4](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-4-accepting-users-who-wish-to-join-an-event-issue))  
3. The creator should be able to give a rating to the searcher after a trip.  ([Use Case #6](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-6-rating-users-issue))  
    * So others could see how trustworthy the searcher is.
4. The creator should be able to give away owner rights of the event to another user.  ([Use Case #7](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-7-leaving-the-event-issue))  
5. The creator should be able to delete searchers from the event.  ([Use Case #4](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-4-accepting-users-who-wish-to-join-an-event-issue))  
    * There has to be a reasonable amount of time until the trip.
6. The creator should be able to block searchers from the event. ([Use Case #4](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-4-accepting-users-who-wish-to-join-an-event-issue))  
    * Different from deleting because blocking would disallow further joining requests by the searcher.  
7. The creator should be able to make a private event.  ([Use Case #1](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-1-event-creation-screen))  
    * The private event would have a special code that could be distributed.  
    * Searchers with the join the event using the code.  
    * If the necessary amount of travellers isn't reached the creator has the option to make the event public.  
8. The creator should be able to chat with other people in the event.  ([Use Case #5](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-5-event-messaging-issue))  
9. (Nice to have) The creator should be able to delete the event at any given time.  ([Use Case #1](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-1-event-creation-screen-issue))  
10. The searcher should be able to explore currently available trips.  ([Use Case #2](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-2--user-searches-for-events-issue))  ([Use Case #8](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-8-exploration-view-issue))
    * There would be a list mode and a swiping mode.
        * In list mode the searcher would see trips fitting to their filters in a list.
        * In swiping mode the searcher would see trips fitting to their filters and then swiping to left or right, depending on whether they're interested or not.
11. The searcher should be able to apply to a trip. ([Use Case #2](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-2--user-searches-for-events-issue))    
    * Possible to apply to multiple trips.
        * Have to be on different dates.
12. The searcher should be able to leave the travelling group.  ([Use Case #7](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-7-leaving-the-event-issue))  
    * With a reasonable amount of time before the trip so the creator could look for a new searcher.
13. The searcher should be able to give a rating to the creator. ([Use Case #6](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-6-rating-users-issue))  
    * So others could see how trustworthy the creator is. 
14. The searcher should be able to chat with other people in the event. ([Use Case #5](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-5-event-messaging-issue))  
15. The users should be able to log in using their Facebook or Google+ account.  ([Use Case #3](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-3-joining-the-application-issue1-issue2))
16. User should have a profile window. ([Use Case #9](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-9-users-profile-view-issue)) ([Use Case #10](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-10-users-profile-info-changes-issue)) ([Use Case #11](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-11-other-users-profile-info-issue))
    * Users have a name, short description and a rating on their profiles.
        * Possibly a picture aswell \*.
    * Users should be able to see other users profile aswell when they are in the same event.
        * Or wishing to accept/deny an user to their event.
    * Users should be able to edit their own name and short description.
        * Possibly a picture aswell \*.
17. Users should be able to access settings in the application. ([Use Case #12](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-12-user-settings-issue))
    * Users can change the notification sound and exclamation mark visibility which shows if there is any action (event join request, message etc.).
        * Users can change the sound volume and exclamation mark visibility by turning it on or off.
18. User should get notifications upon events. ([Use Case #13](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-13-user-gets-notification-when-user-joins-event-messages-issue-1-issue-2))
    * Users get notification with sound and exclamation mark when event happens.
        * Events such as event join request/ event message/ user gets rated.
