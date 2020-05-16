## Linux
```
$ cd ~/qt_procmon
$ git clone https://github.com/google/googletest/ ./lib/googletest
```

## Windows
```
git clone https://github.com/google/googletest/ <qt_procmon root path>/lib/googletest
cd <qt_procmon root path>/lib/googletest
cmake . -Dgtest_force_shared_crt=ON
```