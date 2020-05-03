QT Linux(Ubuntu) environment

```
$sudo apt-get update
$sudo apt-get install build-essential
```

[QT(5.14.2) Link](http://ftp.jaist.ac.jp/pub/qtproject/archive/qt/5.14/5.14.2/)

Qt Setup Path Vm shared <br>

![Vm shared](https://github.com/kwl3434/qt_procmon/blob/master/images/ubuntu%20qt%20images/share.PNG)
![Vm shared](https://github.com/kwl3434/qt_procmon/blob/master/images/ubuntu%20qt%20images/share2.PNG)

Start Setup <br>

![Ubuntu Qt Install 1](https://github.com/kwl3434/qt_procmon/blob/master/images/ubuntu%20qt%20images/ubuntu%20qt.PNG)
![Ubuntu Qt Install 2](https://github.com/kwl3434/qt_procmon/blob/master/images/ubuntu%20qt%20images/ubuntu%20qt2.PNG)
![Ubuntu Qt Install 3](https://github.com/kwl3434/qt_procmon/blob/master/images/ubuntu%20qt%20images/ubuntu%20qt3.PNG)
![Ubuntu Qt Install 4](https://github.com/kwl3434/qt_procmon/blob/master/images/ubuntu%20qt%20images/ubuntu%20qt4.PNG)
![Ubuntu Qt Install 5](https://github.com/kwl3434/qt_procmon/blob/master/images/ubuntu%20qt%20images/ubuntu%20qt5.PNG)
![Ubuntu Qt Install 6](https://github.com/kwl3434/qt_procmon/blob/master/images/ubuntu%20qt%20images/ubuntu%20qt6.PNG)

```
$vi ~/.bashrc
#add line
export PATH=/Qt5.14.2/5.14.2/gcc_64/bin/:/Qt5.14.2/Tools/QtCreator/bin/:$PATH

$source ~/.bashrc
$sudo reboot

$ qmake -version
QMake version 3.1
Using Qt version 5.14.2 in /Qt5.14.2/5.14.2/gcc_64/lib

# apt-get install qtbase5-dev
```