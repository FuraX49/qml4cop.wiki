Install needed packages:

    apt install -y python3-sip python3-pyqt5  python3-pyqt5.qtquick python3-pyqt5.qtserialport 
    apt install -y qtvirtualkeyboard-plugin  pyqt5-dev-tools qmlscene 
    apt install -y qml-module-qtquick2  qml-module-qtquick-controls2 qml-module-qtquick-layouts qml-module-qt-labs-settings \
    qml-module-qtwebsockets qml-module-qt-labs-folderlistmodel qml-module-qtquick-templates2 \
    qml-module-qtquick-window2 qml-module-qtqml-models2 qml-module-qtgraphicaleffects 



cd /opt

git clone https://github.com/FuraX49/qml4cop.git

cd qml4cop

Create the resource image file 

pyrcc5 -o qml_rc.py qml.qrc


