# Weekly Update 10 #
## Reilly ##
### Plans for the coming week ###
My plans for this week include writing my individual progress report paper and working with the team to write and record our slides and presentation. I will also try to implement Pysolr within our Django views for the upload photo page, or at least complete more research on how to upload images to our Solr database using Pysolr, Django, and DropzoneJS. I would like to be able to get our upload image backend completed.

### Progress since last week ###
This week, I finished up the integration of Solr into Django and my PR was merged. This involved tweaking the Haystack tutorial to implement our own image and gallery models in Django and indexes in Solr, as well as adding an admin-protected search page for us to use. I'll be ending the term in a good spot as far as having all of my code I was working on integrated into the master app branch.

Additionally, I did some research on MISR, Pysolr, and user functionalities in Django (e.g. resetting password, deleting account that we will need to add).

Finally, the team worked on and completed our poster draft.

### Problems encountered ###
I will need to discuss the image table schema with our client to make sure the code currently in our repo reflects how we want to store images and other image-related data.

Also, after the bit of research I did on MISR, I think the team will need to talk with our client about how we plan on using MISR datasets to pull geo-related data for uploaded images.