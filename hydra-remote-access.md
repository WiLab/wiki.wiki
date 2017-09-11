## VNC Port Assignments

Bengi: 5901  
Le: 5902  
Paulo: 5903  
Renato: 5904  
Srikanth: 5905  
Travis: 5906  
Jabari: 5911

To add more user change the file /usr/local/bin/start_vnc

## Clients
Windows:  [TightVNC](http://www.tightvnc.com/download/1.3.10/tightvnc-1.3.10_x86_viewer.zip)  
Linux: Remmina or Commandline  
MAC: [Chicken of the VNC](http://downloads.sourceforge.net/project/chicken/Chicken-2.1.1/Chicken-2.1.1.dmg?r=http%3A%2F%2Fsourceforge.net%2Fprojects%2Fchicken%2Ffiles%2FChicken-2.1.1%2F&ts=1453316800&use_mirror=iweb)

### The following commands automatically take into account your username on hydra.  Ports are only needed from your client

## Server Side VNC Startup
`start_vnc <optional screen geometry>`  
Example Desired screen dimensions 1680x1050  

## Server Side VNC Stop
`kill_vnc`  

## Passwords
So the automatic password creation makes passwords in the wrong format, so you will have to create passwords before you can login with VNC using simply the command `vnc4passwd`.  The password created will be your vnc password when prompted.

## User Interface
Update the xstartup in <USER>/.vnc/xstartup to

`xrdb $HOME/.Xresources`

`startxfce4 &`

to run the xfce4 as window manager in the xvnc session.

## Fix the tab in xfc4

When using the Xfce desktop, users may notice that the tab key does not work. This is due to a bug in Xfce sending a super key modifier with the command



To fix this,
Open the 
Xfce Application Menu > Settings > Window Manager

Click on the Keyboard Tab

Clear the Switch window for same application setting

copied from 
https://www.starnet.com/xwin32kb/tab-key-not-working-when-using-xfce-desktop/



