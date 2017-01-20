
# Weekly Update 1 #
## Reilly ##
### Plans for the coming week ###
This week, we will be updating the wireframe prototype and figuring out which Bootstrap theme we will be using. Our client suggested some changes for the website design; we will implement these in our wireframe and complete this task by our meeting next Friday.

### Progress since last week ###
I pushed our updated Tech Review and Design to the repo. I also pushed the script for image scraping along with the image metadata as JSON files to the repo, then submitted a pull request. 

The images themselves are in our shared Google Drive - our client will use these images for initial testing. The Python script uses the Beautiful Soup Python library to scrape the Weather Underground image gallery for pictures. Included in the retrieved data is the date taken, image filename, image URL, comma-separated categories for the image given by Weather Underground, and URL for the gallery page. This metadata is stored in a list of namedtuples and converted to JSON before being written to an output file. All images are then downloaded to the current directory. A command-line argument can be given to change the Weather Underground gallery page used to retrieve images.

### Problems encountered ###
Our client mentioned that uploaded images will need size and resolution restrictions. We will need to add these requirements to our Requirements doc at some point.