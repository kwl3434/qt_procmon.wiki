QT Linux(Ubuntu) environment

```
$sudo apt-get update
$sudo apt-get install build-essential
```

[QT(5.14.2) Link](http://ftp.jaist.ac.jp/pub/qtproject/archive/qt/5.14/5.14.2/)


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
# apt-get install qtdeclarative5-dev
```