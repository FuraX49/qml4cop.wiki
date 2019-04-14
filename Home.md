Welcome to the qml4cop wiki!

cd /opt
git clone https://github.com/FuraX49/qml4cop.git


# *****************************************************
# nano /usr/local/bin/qml4cop
# chmod 775 /usr/local/bin/qml4cop
# *****************************************************

#!/bin/bash
#/usr/local/bin/qml4cop

# ******** QPA Variables *******************
export QT_QPA_EGLFS_HIDECURSOR=1
export QT_QPA_FONTDIR=/usr/share/fonts/truetype/dejavu
export QT_QPA_PLATFORM=eglfs
export QT_QPA_EGLFS_INTEGRATION=none


# *********** SCREEN 5" WaveShare *****************
export QT_QPA_EGLFS_PHYSICAL_WIDTH=108
export QT_QPA_EGLFS_PHYSICAL_HEIGHT=64
export QT_QPA_EGLFS_WIDTH=800
export QT_QPA_EGLFS_HEIGHT=480
export QT_QPA_EGLFS_ROTATION=0

export XDG_RUNTIME_DIR=/tmp/xdg-rtd-${USER}
if  [ ! -d ${XDG_RUNTIME_DIR} ]  ; then
	mkdir -p ${XDG_RUNTIME_DIR}
fi

cd /opt/qml4cop
python3 qml4cop.py -platform eglfs
# *****************************************************
# nano /usr/local/bin/qml4cop
# chmod 775 /usr/local/bin/qml4cop
# *****************************************************

#!/bin/bash
#/usr/local/bin/qml4cop

# ******** QPA Variables *******************
export QT_QPA_EGLFS_HIDECURSOR=1
export QT_QPA_FONTDIR=/usr/share/fonts/truetype/dejavu
export QT_QPA_PLATFORM=eglfs
export QT_QPA_EGLFS_INTEGRATION=none


# *********** SCREEN 5" WaveShare *****************
export QT_QPA_EGLFS_PHYSICAL_WIDTH=108
export QT_QPA_EGLFS_PHYSICAL_HEIGHT=64
export QT_QPA_EGLFS_WIDTH=800
export QT_QPA_EGLFS_HEIGHT=480
export QT_QPA_EGLFS_ROTATION=0

export XDG_RUNTIME_DIR=/tmp/xdg-rtd-${USER}
if  [ ! -d ${XDG_RUNTIME_DIR} ]  ; then
	mkdir -p ${XDG_RUNTIME_DIR}
fi

cd /opt/qml4cop
python3 qml4cop.py -platform eglfs


# *****************************************************
# nano //lib/systemd/system/qml4cop.service
# systemctl enable qml4cop.service
# systemctl start  qml4cop.service
# systemctl daemon-reload
# *****************************************************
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
