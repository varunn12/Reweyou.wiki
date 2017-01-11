###Introduction
We are assuming that we have feeds already in the app's cache(this may be any storage option). Here we'll discuss, how we are fetching and loading reports subsequently in our app. Note- We'll not discuss about error handling here.

###Loading feeds from cache
Upon creation of HomeActivity, our first job is to load reports from cache to prevent user wait time on start.

###Get Latest Report **postid** from cache
At present, only latest 10 posts are cached. Before attaching them to adapter, we'll take a note of the latest report's **postid**. This **latestpostid** variable will help us to keep a track of the latest report, we have in our cache and will be useful while getting new reports from server.

###Getting new reports from server
After we make a post request with params **latestpostid** to the backend server, the server will then return a list of reports that consists of two parts:  
**1.** All the reports whose **postid** is greater than that of our request params **latestpostid**. Infact this is a list of new reports.  
**2.** All the reports whose **postid** is less than or equal to **latestpostid**. This will be useful for refreshing our old feeds which are currently on the user screen

Why are we dividing the list in two parts:

###Handling Response
With the response back to our app as a list with reports as element, appropiate refreshing and adding of reports takes place as described.

**First** part of the list contains new reports hence the code will add them as it is to the recycler view. This is also done in a different way. If the user has scrolled the reports or if the first item isn't visible fully then the scroll position will not be changed while adding items to the top of the list. The new reports adding event will be reported to user by a hanging notification saying '2 New Reports' for example. If the user hasn't scrolled yet or is at the top of the list then the list would be scrolled to top upon adding of new reports.

**Second** part of the list contains the reports which are already on user's screen and to prevent recycler view from creating new views or layout views again, we'll simply update the data by calling 'onbindviewholder' method with some new payloads.

###FAQ's

**1. What if a report is deleted on server? After all the report survives in cache and will be visible to user irrespective to the refreshing of data from server?**  
For this we'll code the 'update data' method in such a way that if a **postid** from response list doesn't match with the respective report's **postid** in the adapter, we'll delete it. After all the order of reports **postid** from response and that of in cache are same. For eg, Let us say we have latest post id in cache as 400. The other report's **postid** are 399,398 ... 391.  We return reports from server and their postid's are 403,402,401,400,399,**388,386** ... 391. You can see that a report with **postid** as **387** is removed by server for some reason. When the 'update data' method checks for the refreshing of a post currently being displayed on the user screen with **postid** 387 isn't there in the response list, it will simply delete it.

**2. Why are not we refreshing the whole data at once when we get server response?**  
This is because of two hassles:  
    1. The scroll position being changed when refreshing the whole data. This will look awkward when a user has scrolled to 2nd or 3rd item and response delays. Imagine yourself how it feels when you are reading a line and the list jumps to top.  
    2. Preventing unnecessary view creation again when we are refreshing our data. This helps to give less processing and thereby saving battery and making app more responsive.

**3. When to update cache with new reports?**  
It's simple, just save the response list's first 10 elements. This group contacts the latest reports. The other old reports excluding these latest 10 in cache are automatically removed. Hence controlling storage on device.

