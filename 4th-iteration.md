## 4th iteration  
**Newest version**
Newest apk file can be found in [application installation](https://github.com/PpesR/Shared-Trip/wiki/Application-installation).  
**Automated tests**  
[The file with tests](https://github.com/PpesR/Shared-Trip/blob/master/SharedTrip/app/src/androidTest/java/remm/sharedtrip/ExampleInstrumentedTest.java)  
**Internal accceptance testing**  
Covered:
* [User Case 1: event creation screen](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-1-event-creation-screen-issue-view)  
No problems  

* [User Case 2: user searches for events](https://github.com/PpesR/Shared-Trip/wiki/Use-cases#use-case-2--user-searches-for-events-issueview-events-info)  
Events can only be searched by titles  
Private events are not implemented yet, so the extension can't be tested.  

**Non-functional requirements verification**  
* "Will be able to run on over 95% Android devices"  

This requirement is controlled by a line of code that can be seen [here](https://github.com/PpesR/Shared-Trip/blob/master/SharedTrip/app/build.gradle#L9). It says that the minimum API level that can use our application is 15.  
Using statistics from this [page](https://www.statista.com/statistics/271774/share-of-android-platforms-on-mobile-devices-with-android-os/) we see that an overwhelming majority (more than 95%) uses Android version 4.0.3+ (API level 15).
Every time we try to write something that would not work on those versions we get notified.  

* "Current users and event data will remain unchanged with new updates and bug fixes"  

Current users and events are held on a server and the application that gets updated is on the user's device. So there is no interaction when a new version comes out.  
If the server needs updates then we will make backups to ensure the safety of data.

**Release notes**  
Link to the [release notes](https://github.com/PpesR/Shared-Trip/wiki/Release-notes#fourth-iteration).  

**Response to the peer-review**  
Link to the [response](https://github.com/PpesR/Shared-Trip/wiki/Peer-review-response).  
The review can also be found on the same page.    