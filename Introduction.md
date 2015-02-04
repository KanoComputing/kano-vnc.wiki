VNC is a technology that lets you see and control KanoOS from another device, just like you would do it sitting in the front of the RaspberryPi.

[x11vnc](http://www.karlrunge.com/x11vnc/) is used on this app.

### GUI

This is an example of how it works from GUI:

1) Launch VNC server (accessible from Apps)

![](http://i58.tinypic.com/315y70k.png)

2) Select a password (6 to 8 characters long)

![](http://i61.tinypic.com/2wqd7ir.png)

3) Now the server is running. Make a note of you ip address

![](http://i61.tinypic.com/ajlzbc.jpg)

4) Go into another device (PC, Mac, laptop, tablet, smartphone...) and open a VNC client

5) Introduce the details 

![](http://i59.tinypic.com/sfky2h.png)

6) You are connected! A notification will be displayed in KanoOS

![](http://i57.tinypic.com/11mc9hv.png)


### Command line

`kano-vnc` can also be executed from the command line. These are the possible arguments
* `status`: print the status of the vnc server
* `start`: initiate the server
* `stop`: stop the server
* `switch`: if the server is running then stop it, otherwise start it
* `clients`: list all the clients connected to the VNC server