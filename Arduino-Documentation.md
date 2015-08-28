We used an external API which handles the basic function of the car and the
sensor, such as move a certain distance in a direction, and return distance
value when the sensor detect an object. You can find information about the
[Smartcar](https://github.com/platisd/smartcar_core) and its [sensors](https://github.com/platisd/smartcar_sensors) [here](https://github.com/platisd).

##Models
All the design manuscripts of models of the sketch and its key components can
be found in the [Arduino manuscript folder](https://github.com/GallopingSnaiI/SmartCar/tree/master/Arduino/Arduino%20manuscripts) in the repository. They are:

###state diagram
model how the car system's state switches to react to internal and external
events

###sequence diagram
shows the message interactions between the app and the car system components

###main route flow chart
illustrates the general structure of the sketch

###automode flow chart
shows the work flow of the automode

###key functions flow chart
Models crucial functions for obstacle detection, goForwardSafe(int) and isFrontClear().
