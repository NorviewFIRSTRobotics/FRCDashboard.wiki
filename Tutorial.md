The FRCDashboard is an application built in Electron for displaying information and configuring the properties of a First Robotics Competition Robot.

It uses a library called Dashmod to give a extensible json driven modular component system for the display of a variety of information and configurations for a robot.

The basic principles of this dashboard start with a Module and an Entry.
The dashboard holds a list of Modules which in turn hold a list of Entries.

To start creating this a `modules.json` file should be created in the user's home directory 
  Windows: this is located at `C:/User/<Username>/modules.json`
  Linux: this is located at `/home/$user/modules.json`

The initial structure of the `module.json` is as follows
```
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

A basic Entry consists of a type value and a data object, all subclass of Entry follow this struct.
The existing Entries include Header, StringValue, NumberValue, Selector, Graph, and Camera.

A Header entry allows you to override the default properties of the header of a Module.
```
{
  "type": "header",
  "data": {
    "background": <css background entry>, //can contain a color or even an image url
    "color": <css text color entry>
  }
}
```

A StringValue entry displays a line of text on the dashboard

```
{
  "type": "stringvalue",
  "data": {
     "prefice": <Line of text that will appear before this entry>,
     "key": "/UniqueID/Key", //Location for the NetworkTable value to display (ex. /SmartDashboard/robotPhase )
     "id": //value for the css id for theming
  } 
}
```

A NumberValue entry displays a number value on the dashboard

```
{
  "type": "numbervalue",
  "data": {
     "prefice": <Line of text that will appear before this entry>,
     "key": "/UniqueID/Key", //Location for the NetworkTable value to display (ex. /SmartDashboard/robotPhase )
     "id": //value for the css id for theming
  } 
}
```


