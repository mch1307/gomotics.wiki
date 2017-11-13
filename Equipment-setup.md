# Prerequisites
### NHC:
IP module is needed and should be up and running on your LAN
### Jeedom:
**Version 3.1.8 is required.**

**The script plugin must be installed.**

API key activated (Access, HTTP, JSON RPC and TTS)
![apisetup](https://user-images.githubusercontent.com/17752394/29483994-b50571d8-84b5-11e7-9a68-ff0b4b5739e3.jpg)

gomotics will match the equipment using the location and name. This means that the rooms (lieux) names in NHC must match the name of objects in Jeedom and that the action name in NHC must match the name of the equipment (script) in Jeedom. The case is not sensitive.

The following part will illustrate an example of one object that gomotics will be able to match.
> Avoid sepcial characters like "&" as it is not always supported in Jeedom

# NHC setup
We will use the following example: a simple light setup as follows in NHC:

![](http://i.imgur.com/xMpPwW9.png)
![](http://i.imgur.com/KcQ2icb.png)

Note that the action is linked to the "smartphone". This will ensure that the state is propagated on the IP module.

## Jeedom Object (room)
**Starting with v0.4.0, gomotics can automatically create objects and underlying equipments and scripts in Jeedom.
Activate this feature by correctly setting up the AutoCreateObjects and GMHostPort parameters.**

The following shows how the setup in Jeedom shoud be done.

Setup Jeedom object as room ("Lieux") have been setup in Niko, sharing the exact same name than the one defined in Niko Home Control.
Case is not sensitive.

![JeedomObject](http://i.imgur.com/szznCAk.png)

## Jeedom Equipment

**The "Script" plugin must be installed on Jeedom**

Create new equipment of type Script

![](http://i.imgur.com/Ohi9azl.png) 
![](http://i.imgur.com/ZZWw6Is.png) 
![](http://i.imgur.com/xI7rhC2.png)
![](http://i.imgur.com/FcNnCN4.png)

Now setup the different scripts (cmd) that will allow the equipment to send commands and receive updates to/from gomotics. The script names must be on/off/dim and updState. The "info" should be named "state".

1. "state": info script: a script that will allow Jeedom to know the current state of the device:
![](http://i.imgur.com/OOH21ms.png)
2. "on": action script (http) will allow Jeedom to switch the NHC device on. The value "21" in the example is the Jeedom ID of the "Ecl. Escalier" equipment. This is the only part that will be setup as display (Afficher). The script should be: http://host:port/api/v1/jeedom/21/#slider#  where 21 is the jeedom ID of the device
![](http://i.imgur.com/lSaK6Nj.png)
3. "off": action script (http) will allow Jeedom to switch the NHC device off. The value "21" in the example is the Jeedom ID of the "Ecl. Escalier" equipment. The script should be: http://host:port/api/v1/jeedom/21/#slider#  where 21 is the jeedom ID of the device.
4.  "updState": action script (script) that does nothing, but allows the module to update the equipment's state in Jeedom without sending a real command (retour d'état)
![](http://i.imgur.com/In3JOTa.png)

The final setup should look like this:
![](http://imgur.com/ucQyZee.png)

> Pay attention to use the right port. By default, gomotics will listen on port 8081

