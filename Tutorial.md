The FRCDashboard is an application built in Electron for displaying information and configuring the properties of a First Robotics Competition Robot.

It uses a library called Dashmod to give a extensible json driven modular component system for the display of a variety of information and configurations for a robot.

The basic principles of this dashboard start with a Module and an Entry.
The dashboard holds a list of Modules which in turn hold a list of Entries.

To start creating this a `modules.json` file should be created in the user's home directory 
  Windows: this is located at `C:/User/<Username>/modules.json`
  Linux: this is located at `/home/$user/modules.json`

The initial structure of the `module.json` is as follows
```json
{
"mymodule": [
{
//entries...
}
],
"anothermodule": [

]
}
```
