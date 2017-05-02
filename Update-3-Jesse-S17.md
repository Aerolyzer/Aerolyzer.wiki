# Weekly Update 3 #
## Jesse ##
### Plans for the coming week ###
For the upcoming week, my plan is to alter the EXIF data retrieval class into a more general image data retrieval class which retrieves both EXIF and RGB data. Moreover, I plan to come up with a way to retrieve RGB values, and manipulate them to determine if an image is a landscape/sky.

### Progress since last week ###
This week I pushed the changes on the image restriction class from the previous week into a PR, along with a draft of the EXIF data retrieval class. 

### Problems encountered ###
This week, I realized while creating the EXIF data retrieval class that we might want to make this a more general class, such as an image data retrieval class.