# 金山云实时通话使用指南
当前支持一对一连麦，一对多连麦处于开发中。
rtcStreamer类负责底层传输。
kit类负责渲染。

## 属性说明
* registerURL

注册服务器地址，所有连麦客户端需要在注册服务器上登记方可以进行连麦功能。

* localUID	

APP UID名，用于标示用户。

* videoFPS	

视频的帧率
* AvgBps

视频的平均传输码率

* MaxBps

视频的最大传输码率

* sampleRate	

音频的采样率

*remoteWidth	

对端视频宽度（接收数据小窗显示，可以设置该参数进行缩放）

* remoteHeight	

对端视频高度（接收数据小窗显示，可以设置该参数进行缩放）

## 接口说明
* RTC初始化，需要初始化registerURL
```
    _kit = [[KSYGPUStreamerKit alloc] initWithDefaultCfg];
    _kit.rtcSteamer.registerURL =@"sip:vcloudlinphone03.test.ksyun.com";  
    int ret = [_kit.rtcSteamer initRTC];
```
* 注册，需要初始化localUserId
```
    _kit.rtcSteamer.localUserId = @"12121212";
    int ret = [_kit.rtcSteamer registerRTC];
```

* 发起连麦呼叫
```
    NSString * remoteId = @"12344321";
    int ret = [_kit.rtcSteamer startCall:[remoteid UTF8String]];
```
