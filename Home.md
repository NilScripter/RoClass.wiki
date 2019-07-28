## Welcome!
Thank you for taking the time to read this wiki and learning how to use RoClass.

Before we start, these tutorials assume you know:
* classes
* inheritance
* public and private values (with their differences)

*(This is meant to be used in Roblox, however, there may be some use cases outside of Roblox)*

## Uses
Obviously, RoClass is used to create classes.  However, it is quite easy to do so with metatables.  These are some things
that normal, metatable classes cannot achieve:

### Private Values
   - In some cases, you want some values in your class to be private, which cannot be done with metatable OOP.
### Automated Getters and Setters
   - Typing getters and setters can become tedious.  RoClass creates them for you, including a way to edit their names
### Locked and ReadOnly Values
   - Locked and ReadOnly values are used by Roblox themselves.  This functionality allows users to have more control over their classes
### A 'Signal' class
   - Since Roblox has Events and Connections (rather than loops), you can utilize a 'mock' version of this. This class is exactly like the Connection API.

### And much more!

### Get Started: [Setting Up RoClass](https://github.com/NilScripter/RoClass/wiki/Setting-Up-RoClass)