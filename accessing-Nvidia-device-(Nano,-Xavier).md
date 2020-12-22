### one sure way is to use ttyA* with baud rate of 115200
1. install 'screen'
2. dmesg | grep --color 'tty'
3. sudo screen /dev/ttyACM0 115200
4. login creds 'jetbot jetbot' 'sozipum 0504'

### other alternatives are:

1. connected input and display directly
2. wifi 'nmcli device wifi list', 'sudo nmcli device wifi connect <name> <password>', 'ifconfig'
3. remote desktop control using x11-apps and pcmanfm 'ssh -X sozipum@ip', 'export DISPLAY=:10', 'xeyes &', 'sudo apt install x11-apps', 'sudo apt install pcmanfm', 'pcmanfm &', 'exit'