## 推流端调试信息

### 1. 通用信息

#### （1）获取版本号

通过KSYStreamerBase类的[getKSYVersion](http://ksvc.github.io/KSYLive_iOS/doc/html/Classes/KSYStreamerBase.html#//api/name/getKSYVersion)方法获取当前版本信息

```
[_kit.streamerBase getKSYVersion];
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

### 2. 推流参数相关（用户设置）

### 3. 推流状态相关

#### （1）当前推流状态

* 通过KSYStreamerBase类的[streamState](http://ksvc.github.io/KSYLive_iOS/doc/html/Classes/KSYStreamerBase.html#//api/name/streamState)可查询当前推流状态

```
_kit.streamerBase.streamState
```

* 通过KSYStreamerBase类的[getCurStreamStateName](http://ksvc.github.io/KSYLive_iOS/doc/html/Classes/KSYStreamerBase.html#//api/name/getCurStreamStateName)可获取字符串形式表示的推流状态

```
[_kit.streamerBase getCurStreamStateName]
```

#### （2）当前编码的视频码率大小

通过KSYStreamerBase类的[encodeVKbps](http://ksvc.github.io/KSYLive_iOS/doc/html/Classes/KSYStreamerBase.html#//api/name/encodeVKbps)可获取当前编码的视频码率大小

```
_kit.streamerBase.encodeVKbps
```

#### （3）当前编码的音频码率大小

通过KSYStreamerBase类的[encodeAKbps](http://ksvc.github.io/KSYLive_iOS/doc/html/Classes/KSYStreamerBase.html#//api/name/encodeAKbps)可获取当前编码的音频码率大小

```
_kit.streamerBase.encodeAKbps
```

#### （4）当前编码的平均视频帧率

通过KSYStreamerBase类的[encodingFPS](http://ksvc.github.io/KSYLive_iOS/doc/html/Classes/KSYStreamerBase.html#//api/name/encodingFPS)可获取当前编码的平均视频帧率

```
_kit.streamerBase.encodingFPS
```
