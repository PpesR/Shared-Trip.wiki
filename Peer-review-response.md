# Peer review response
## Code review
* The date is now shown correctly   
## Acceptance test 
* The application crashing on joining an event should be fixed  
* The search bar is a problem, because it does not scale correctly on API level 24, so it was made a fixed size. The search bar will be made a little bit of bigger, but it will have problems on smaller screens. In recent discussions in the future the minimum API level will probably be raised so the bar can be made fully scalable  
* It was discussed with the client that the creator will not be adding a description of a "perfect travelmate", but will read the profiles of people who request to join instead. UC1 has been updated  
* The "€ per night" was not implemented when the review was written and was just using the total value as a placeholder  
* Logging in with a different Facebook account should not cause problems anymore


The review:  
> **Code review**  
Overall, the code is well-structured, follows object-oriented programming patterns and Java coding conventions. In addition, the folder structure is intuitive to navigate. Although more comments would have been helpful, we didn't find any major flaws in the logic.  
During event creation, the chosen dates in the When? section are offset by one month in the  field they're displayed in (eg. choosing 26. January displays as 2018-00-26). Because of this, when January is chosen and the event is created, it isn't displayed on the main page. Small changes should be made to DatePickerFragment.java to fix this. [Screenshot](https://i.imgur.com/BpCY0V4.png)  
**Installation test**  
Following the application installation instructions we had no problems getting the application up and running in our environment.  
We also downloaded the code from the repository and ran the application on an emulator using the latest version of Android Studio. This was also a very straightforward process.  
**Acceptance test**  
The application crashes on joining the event, but the request goes through. This is a problem on not only API level 24, as stated in the release notes, but presumably every level under 25.  
The main search bar is partially hidden behind the events navigation bar at certain screen resolutions. [Screenshot](https://i.imgur.com/hSb33Lf.png)  
The event creation functionality does not allow the creator to give a description of preferred travelling partners as per UC1.  
During event creation, there's a field "Total cost (euros)", which after the event has been created is displayed as "€ per night" with the same amount on the event's page.  
The application kept crashing after trying to log-in a second time with a different Facebook account  
