# Weekly Update 4 #
## Jesse ##
### Plans for the coming week ###
This upcoming week, we have our code freeze Monday. Therefore, my plans are to solidify the EXIF tags, and debug all of the restriction and image data retrieval functions before Monday. Then I will hopefully build upon the is_landscape function after conferring with our client next Wednesday, and begin making any necessary changes prior to Expo.

### Progress since last week ###
This past week, altered the EXIF data retrieval class to be a general image data retrieval class which has functions to retrieve both EXIF and RGB data. Moreover, using OpenCV for the RGB retrieval, I began looking into ways in which we can test whether or not an image is a landscape/sky. 

### Problems encountered ###
One problem I encountered involved the is_landscape function. I originally brought in the RGB values using matplotlib, but now that our client would like histograms of the RGB values I found it more prudent to use OpenCV. Therefore, I had to rewrite some of that code to produce the histograms using this method.