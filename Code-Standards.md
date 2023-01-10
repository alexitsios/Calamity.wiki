_WIP_

# General Practices
* For the most part I use Microsoft's recommendations for C#, and I also like to add { } in new lines, and even when not necessary (like on an if with a single statement). Making sure the code is properly spaced helps a lot when reading it and trying to understand how it works.
* If a script gets too big (say, above 500~700 lines), we should consider splitting it. A big file not only reduces the performance of Visual Studio, but also takes longer to edit and maintain
* Classes should be defined in a separate file. Declaring multiple classes in a single file clutters the screen to much, specially when the classes are not directly related to one another
* Enums can be declared on a single file (but I'm still thinking about this one, since enums are usually really short and have almost no logic)

# Naming Standards