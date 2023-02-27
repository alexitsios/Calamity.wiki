_WIP_

# General Practices
* For the most part I use Microsoft's recommendations for C#, and I also like to add { } in new lines, and even when not necessary (like on an if with a single statement). Making sure the code is properly spaced helps a lot when reading it and trying to understand how it works.
* If a script gets too big (say, above 500~700 lines), we should consider splitting it. A big file not only reduces the performance of Visual Studio, but also takes longer to edit and maintain
* Classes should be defined in a separate file. Declaring multiple classes in a single file clutters the screen to much, specially when the classes are not directly related to one another
* Enums can be declared on a single file (but I'm still thinking about this one, since enums are usually really short and have almost no logic)

# Naming Standards

# Workflow

Issues will be picked up from the log. Mark it in as yours and move it to _TODO_. When you start work, change the issue's status to _In progress_. 
All programming work is done in a personal branch. When the work is complete, perform a pull request and change the issue's status to Done. 
Pull requests will be reviewed by Derek and then merged with main. 

# Builds and Testing
Usually versioning is set to major and minor updates. For now we will use timestamp versioning until we have a better understanding of what constitutes major and minor updates and milestones. 

A new build will be created every week for non-technical QA. This will be done the day following every sprint meeting (saturday currently). The naming convention is as follows: X.Y.Z. 
X = how many completed episodes exist in the project. With none complete, this will be a zero. 
Y = the current month. We will use a single digit for jan - sept. Then two digits to represent oct - dec.  
Z = the current week. 1 to 4 or 5 depending on the month. 
If a year goes by without an episode being completed and the version would be identical to an already existing one, the project is most likely dead in the water. 


Example: Friday the 20th is the next sprint meeting. On Saturday the 21st, a build will be generated with version number 0.1.3. It is the third Saturday of the month. 