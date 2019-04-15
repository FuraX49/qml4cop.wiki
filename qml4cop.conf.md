File configuration in /etc/qml4cop/qml4cop.conf

```
[OctoPrint]
apikey=4F9E3315494B439D823516D29EBC7157
printerProfile=_default
url=http://192.168.0.8:5000
userkey=6042E4EFD5FF4F4987F347116E6B83F6
username=qml4cop

[Window]
height=480
rotation=0
width=800

[_default]
bedABS=100
bedPLA=60
extABS=210
extPLA=180
fanNb=1
printerPort=/dev/octoprint_1

[mingda_dual]
bedABS=90
bedPLA=60
extABS=210
extPLA=180
fanNb=2
printerPort=/dev/octoprint_1
```


In "OctoPrint  Settings" and "Access Control" add a user, after change it password for active the user apiKey. 

When done  complete OctoPrint section whith the  username & userkey.
printerprofile is the identifier not the name of "Printer Profiles"!
url can be a remote ip (ex:192.168.0.24:5000).

In the Printer profil section adjust the T°  the printerPort & fanNb.

In window section you an adjust screen resolution and orientation.
