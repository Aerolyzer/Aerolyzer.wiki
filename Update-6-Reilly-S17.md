# Weekly Update 6 #
## Reilly ##
### Plans for the coming week ###
This week, our team will be getting ready for expo! We won't be working on any more code, other than fixing issues that arise when we push to production. We are also going to turn in our progress report and presentation on Monday. On Friday morning, we will pick up our poster and head to expo. 

### Progress since last week ###
This past week, I continued working on the issues in our repos. Mainly, I migrated the image restriction code from the App repo to the Aerolyzer repo and update Jesse's code in the Aerolyzer repo so that it works within our Django views. This involved importing the Aerolyzer package instead of calling functions from files. We will need to return EXIF tags if all checks pass. Additionally, I changed our weather API key to use the key associated with our google group's account. I also 
updated our lint file to make variables camelCase, as well as change our views to copy images to our installDir rather than move them from the media folder. Finally, I worked on our midterm progress report and presentation.

### Problems encountered ###
Our team implemented our own code freeze for today, but I still have outstanding PRs that have not been reviewed or merged. Hopefully they will be merged before we push everything to production Sunday.