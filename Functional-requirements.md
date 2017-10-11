# Functional requirements  
The system has two roles: creator and searcher. Users means creators and searchers combined.  
1. The creator should be able to create events ([Use Case #1](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-1-creating-an-event-and-finding-other-users))  
    * The event should have the following information about the trip:
        * Photo of the location
        * Short description
        * Preferences for travelling partners (e.g vegan, smoker, with children)
2. The creator should be able to choose whether they approve a searcher.  ([Use Case #4](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-4-accepting-users-who-wish-to-join-an-event))  
3. The creator should be able to give a rating to the searcher after a trip.  ([Use Case #1](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-1-creating-an-event-and-finding-other-users))  
    * So others could see how trustworthy the searcher is.
4. The creator should be able to give away owner rights of the event to another user.  ([Use Case #1](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-1-creating-an-event-and-finding-other-users))  
5. The creator should be able to delete searchers from the event.  ([Use Case #1](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-1-creating-an-event-and-finding-other-users))  
    * There has to be a reasonable amount of time until the trip.
6. The creator should be able to block searchers from the event. ([Use Case #1](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-1-creating-an-event-and-finding-other-users))  
    * Different from deleting because blocking would disallow further joining requests by the searcher.  
7. The creator should be able to make a private event.  ([Use Case #1](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-1-creating-an-event-and-finding-other-users))  
    * The private event would have a special code that could be distributed.  
    * Searchers with the join the event using the code.  
    * If the necessary amount of travellers isn't reached the creator has the option to make the event public.  
8. The creator should be able to chat with other people in the event.  ([Use Case #1](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-1-creating-an-event-and-finding-other-users))  
9. (Nice to have) The creator should be able to delete the event at any given time.  ([Use Case #1](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-1-creating-an-event-and-finding-other-users))  
10. The searcher should be able to explore currently available trips.  ([Use Case #2](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-2--user-searches-and-joins-an-event))  
    * There would be a list mode and a swiping mode.
        * In list mode the searcher would see trips fitting to their filters in a list.
        * In swiping mode the searcher would see trips fitting to their filters and then swiping to left or right, depending on whether they're interested or not.
11. The searcher should be able to apply to a trip. ([Use Case #2](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-2--user-searches-and-joins-an-event))    
    * Possible to apply to multiple trips.
        * Have to be on different dates.
12. The searcher should be able to leave the travelling group.  ([Use Case #2](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-2--user-searches-and-joins-an-event))  
    * With a reasonable amount of time before the trip so the creator could look for a new searcher.
13. The searcher should be able to give a rating to the creator. ([Use Case #2](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-2--user-searches-and-joins-an-event))  
    * So others could see how trustworthy the creator is. 
14. The searcher should be able to chat with other people in the event. ([Use Case #2](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-2--user-searches-and-joins-an-event))  
15. The users should be able to log in using their Facebook or Google+ account.  