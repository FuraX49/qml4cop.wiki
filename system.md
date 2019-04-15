

Disable toggle service and replace it with  qml4cop

systemctl stop toggle.service

systemctl disable toggle.service

Create the new qml4cop service :

nano /lib/systemd/system/qml4cop.service

    [Unit]
    Description=Qml for Client OctoPrint/Umikaze Graphical user interface
    After=octoprint.service sgx-startup.service
    Requires=octoprint.service sgx-startup.service
    
    [Service]
    Type=simple
    ExecStartPre=/bin/systemctl stop getty@tty1.service
    ExecStartPre=/bin/bash -c '/bin/echo 0 > /sys/class/graphics/fbcon/cursor_blink'
    ExecStart=/usr/bin/sudo -u octo /usr/local/bin/qml4cop
    ExecStopPost=/bin/systemctl start getty@tty1.service
    ExecStopPost=/bin/bash -c '/bin/echo 1 > /sys/class/graphics/fbcon/cursor_blink'
    
    [Install]
    WantedBy=basic.target

systemctl start qml4cop.service

systemctl status qml4cop.service --no-pager

systemctl enable  qml4cop.service

systemctl deamon-reload


