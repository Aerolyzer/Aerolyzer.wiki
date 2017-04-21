# Weekly Update 3 #
## Reilly ##
### Plans for the coming week ###
For the upcoming week, I plan to continue working on integrating the pieces of our project together by addressing our client's comments for our latest PR. This will involve adding a call to exifread, creating a dictionary with GPS tags to send to the wunderground script, and deleting an image if it wasn't able to be verified/processed. 

I will also work with Sophia to store images in our database once all checks have passed and aerosol data was able to be captured. This will involve using Pysolr, which (from my research) should be pretty easy to implement.

### Progress since last week ###
This past week, I completed my PR for upload photo functionality and integrating the pieces of our project together. This involved updating the skeleton pages for uploading photos to have functionality, editing the views and using sessions to piece each part together, and adding comments/pseudocode for how the final product would eventually work (since not all scripts have been written/tested). I also submitted our poster draft 2.

### Problems encountered ###
Since we are going to be working on uploading to our Solr database, we will need to review our current schema with the team. I think the current types for exif and weather data (one string) will not be what we want; instead, we will probably want fields for each aspect of the exif and weather data, such as one for GPS coordinates, one for color channels, etc.