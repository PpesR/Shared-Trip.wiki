## Non-functional requirements  

Application backend is written mostly in Java, frontend in Ionic + AngularJS.

1.	Performance 
* searching for events will show results in less than 10 seconds 
* when creating a new event it will be available and shown in less than a minute
* The application should have 0 CSS mistakes according to CSS Validator
2.	Availability 
* will be available 90% of the time (will be down for couple of hours a week) all over the world when Internet access is provided
* will be able to run on over 95%  Android devices
3. Scalability 
* search time while browsing will increase linearly depending on the number of restrictions and specifications of search
4.	Usability 
* after onboarding approximately 80% of users should get hold of basic application functions such as browsing events, creating new  events, joining events
5. Reliability 
* returns correct up-to-date event info while browsing
6. Security 
* sensitive information such as emails, phone numbers, browsing data etc are stored in app’s private files, which will be deleted when app is uninstalled
* only authorized users are allowed to use the application
7. Modifiability 
* current users and event data will remain unchanged with new updates and bug fixes
8. Maintainability
* users don't have to reinstall app after minor bug fixes and updates

Performance, availability, response times, reliability can be checked with Android Studio Profiler and Systrace.
Dalvik Debug Monitor Server shows information about running state of the application. With Traceview and dmtracedump it is possible to see which methods require most time. 