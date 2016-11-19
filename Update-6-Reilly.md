# Weekly Update 6 #
## Reilly ##
### Plans for the coming week ###
This upcoming week, our team is going to begin working on our design doc. We will look into the IEEE Std 1016-2009 document and research examples to get started with our design. We will also talk to our client about the design doc as we work on it (via slack) in order to clarify anything we aren’t sure about. Finally, we will need to discuss which parts of the design doc each of us will work on in addition to writing about our specific technologies from the tech review. The design is our only class assignment to work on this week.

During our meeting Friday, we went over some of the code guidelines that should be implemented in the Pylint file. I am going to continue working with the team to come up with a style for Aerolyzer. Should they change as time goes on, I will add these configurations to the aerolyzer_lint_file in the repo. 

### Progress since last week ###
On Monday, I turned in our tech review files via github. For the tech review, I researched technologies for our coding environment, database, and EXIF metadata extraction. Our team had already chosen to go with Pylint for the coding environment, so I talked about moving forward with that in the tech review. Then, after completing research and analyzing tradeoffs, I concluded that we would use MySQL for a database and the ExifRead Python package for extracting EXIF data.
I also started our design doc by creating a tex template, along with other needed files (such as a Makefile, IEEE files, and a bib file). We aren’t yet sure what sections will be required for the design, so at the moment our template has the same sections as the IEEE Std document. We will change these once we get a chance to discuss the exact format with our TA and/or professors.

Lastly, I committed a Pylint file for our project called aerolyzer_lint_file in the repo. I will be in charge of maintaining this file going forward. I also added our Pylint information to the wiki. Our TA told me I could install files on the school server without root privileges using the command “python setup.py install --user," and this allowed me to get Pylint setup in my own coding environment.  


### Problems encountered ###
I ran into a problem checking in our tech review files: somehow I was unable to push changes to my specific branch for the tech review issue I created. I ended up adding files manually via the online github interface in order to meet the midnight deadline. Over the next few days I tried to figure out what went wrong, but I’m still not sure; I was able to get back on master and then on a new branch to check in my pylint files with no issues. The problem seems to be fixed, though, so hopefully I don’t run into this issue again.

