## 推流端调试信息

### 1. 获取版本号

* 使用KSYGPUStreamerKit类集成时可直接调用[getKSYVersion](http://ksvc.github.io/KSYLive_iOS/doc/html/Classes/KSYGPUStreamerKit.html#//api/name/getKSYVersion)方法获取当前版本信息

```
[_kit getKSYVersion]
```

* 自定义集成时可调用KSYStreamerBase类的[getKSYVersion](http://ksvc.github.io/KSYLive_iOS/doc/html/Classes/KSYStreamerBase.html#//api/name/getKSYVersion)方法获取当前版本信息

```
[_streamerBase getKSYVersion];
```

### 2. 推流参数相关（用户设置）

### 3. 推流状态相关

#### （1）获取当前推流状态

* 获取当前的推流状态[streamState](http://ksvc.github.io/KSYLive_iOS/doc/html/Classes/KSYStreamerBase.html#//api/name/streamState)

```
_kit.streamerBase.streamState
```

* 获取当前推流状态对应的字符串[getCurStreamStateName](http://ksvc.github.io/KSYLive_iOS/doc/html/Classes/KSYStreamerBase.html#//api/name/getCurStreamStateName)

```
[_kit.streamerBase getCurStreamStateName]
```
#### （2）获取当前推流的事件ID

通过KSYStreamerBase类的[streamID](http://ksvc.github.io/KSYLive_iOS/doc/html/Classes/KSYStreamerBase.html#//api/name/streamID)可获取当前推流的事件ID

```
_kit.streamerBase.streamID
```

#### （3）获取当前推流的rtmp服务器的主机IP

通过KSYStreamerBase类的[rtmpHostIP](http://ksvc.github.io/KSYLive_iOS/doc/html/Classes/KSYStreamerBase.html#//api/name/rtmpHostIP)可获取当前推流服务器的主机IP

```
_kit.streamerBase.rtmpHostIP
```