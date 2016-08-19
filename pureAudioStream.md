### 分辨率进阶设定
#### 1. 目的
场景1：当主播在用手机直播的过程中不可避免的会收到通知、信息，或需要点击home键回到桌面的情况，或需要有锁屏的需求；
场景2: 主播不做任何切后台操作，主动切换到纯音频推流；
在这样的情况下我们的SDK提供了纯音频推流的功能。
#### 2. 使用说明
快速集成，KSYGPUStreamerKit是我们已经通过长时间调试的一个封装类，性能优化、线程安全，使用它可得到本SDK提供全部功能。
```
场景1:进入后台纯音频推流开关
开启后台纯音频推流：
_kit.capDev.bPauseCaptureOnNotice = YES；(默认开启YES)
关闭后台纯音频推流：
_kit.capDev.bPauseCaptureOnNotice = NO;
```
```
场景2:主播手动开启关闭纯音频推流开关：
主播手动开启纯音频推流
_kit.streamerBase.bWithVideo = YES;
主播手动关闭纯音频推流
_kit.streamerBase.bWithVideo = YES;
```
#### 3. 资源占用
|配置类型 |音视频推流| 纯音频推流|
| :---: | :---:| :---:|
|CPU占用|![normalCPU.png](http://ks3-cn-beijing.ksyun.com/ksy.vcloud.sdk/picture/normalCPU.png)|![pureAudioCPU.png](http://ks3-cn-beijing.ksyun.com/ksy.vcloud.sdk/picture/pureAudioCPU.png)|
GPU占用对比（预览360P，推流360P／ 预览720P，推流360P）![SEQ](http://ksvc.github.io/KSYLive_iOS/html/img/demotion360GpuUse.png)![SEQ](http://ksvc.github.io/KSYLive_iOS/html/img/demotion720GpuUse.png)
![normalCPU.png](http://ks3-cn-beijing.ksyun.com/ksy.vcloud.sdk/picture/normalCPU.png)

#### 4. 效果对比