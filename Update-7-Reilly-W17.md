# Weekly Update 7 #
## Reilly ##
### Plans for the coming week ###
This week, Sophia and I will continue implementing the user features and hopefully move on to the gallery and upload photo pages. We decided to use a SQL database for user info and the Solr database for image info. Our idea right now is to have usernames and an ID act as keys for pulling a specific user's pictures into view for the gallery page, so we will try to get that set up this week. 
Next, my plan is then to start working on some of the EXIF code with Jesse. Specifically, figuring out how to execute Python scripts in Django and then testing a script to run ExifRead on images.

### Progress since last week ###
This week, I worked with Sophia to integrate Solr and Django to implement the login/signup functionality. So far, the signup and login works - however, we still need to make sure users are being added correctly. I also added some skeleton user pages, and we turned in our required signed documents.

### Problems encountered ###
We ran into trouble trying to integrate Solr and Django, but our client helped us figure it out. I was also concerned about pushing my code and how everything will work in production, so we will see how that pans out in the next couple of weeks.

At some point, we will need to further update our documents by reviewing our client's comments from our midterm progress report. We will also need to add to our database schema in the design doc to reflect our use of SQL for users and Solr for images, as well as our decision to only gather an email, username, and password for the user table. 