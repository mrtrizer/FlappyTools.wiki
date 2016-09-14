***Project folder rename***

When you use Qt target and rename folder of flappy project, do not forget remove .pro.user file from targets/qt/ folder to reconfigure qt kits. Otherwise, you will get errors when qmake calls ```flappy prebuild qt``` from previous destination.

```
 [INFO] FlappyTools: /usr/bin/flappytools/scripts/..
 [ERROR] Wrong project dir. Can't find project configuration.
```