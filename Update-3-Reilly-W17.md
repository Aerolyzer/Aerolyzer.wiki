
# Weekly Update 3 #
## Reilly ##
### Plans for the coming week ###
This week, we are going to narrow down a specific Bootstrap theme and create our site's Home and About pages. This will give us CSS and a general skeleton to work with for implementing the rest of the site. 

We will also be gathering EXIF data from various mobile images and aggregating info about mobile-specific tags. We will use the results to refine our restrictions, specifically the requirements that the image be taken on a mobile phone, free of editing/filtering, of type .jpg, and greater than a minimum resolution. We will be using Apache Zeppelin to accomplish this.

Finally, we will be looking into Exif.js as a way to import EXIF data from user's images in Python/javascript.

### Progress since last week ###
This past week, we worked on updating the wireframe prototype and created a working wireframe to guide our implementation. We also talked about the database design and came up with the tables for our schema. Our team is on the same page for our data flow, our UX, and how we will get data from users to our server.

### Problems encountered ###
Since we worked on our database design and made some changes, these will eventually need to be added to our Design doc. Additionally, we will probably end up using Exif.js for our implementation (rather than the ExifRead Python library); this change will need to be reflected in our Tech Review and Design doc as well. Finally, we will need to update our requirements to include a constraint for uploading only .jpg images.