#场景
当客户想要从耳机中听到自己的声音时。
#方法
初始化   
```
_micMonitor = [[KSYMicMonitor alloc]init];
```
开启耳返
```
[_micMonitor start];
```
结束耳返
```
[_micMonitor stop];
```
设置耳返的音量
```
[_micMonitor setVolume:_micMonitorvalue];
```