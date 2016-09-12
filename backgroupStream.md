### 后台推流
#### 1. 目的
当主播在用手机直播的过程中不可避免的会收到通知、信息，或需要点击home键回到桌面的情况，或需要有锁屏的需求；
#### 2. 使用说明
快速集成，KSYGPUStreamerKit是我们已经通过长时间调试的一个封装类，性能优化、线程安全，使用它可得到本SDK提供全部功能。
```
进入后台纯音频推流开关
开启后台纯音频推流：
_kit.capDev.bPauseCaptureOnNotice = YES；(默认开启YES)
关闭后台纯音频推流：
_kit.capDev.bPauseCaptureOnNotice = NO;
```
#### 3. 资源占用
|配置类型 |音视频推流| 纯音频推流|机型|
| :---: | :---:| :---:|:---:|
|CPU占用|![SEQ](https://github.com/ksvc/KSYLive_iOS.wiki/images/normalCPU.png)|![pureCpu.png](https://github.com/ksvc/KSYLive_iOS.wiki/images/pureCpu.png)|IPhone 5s|
GPU占用对比（音视频推流／ 纯音频推流）机型：iPhone 5s![SEQ](https://github.com/ksvc/KSYLive_iOS.wiki/images/pureCpu.png)
在纯音频推流时，视频将不会渲染到屏幕上，这样就不会使用GPU，这里就不再贴出图片了。
![Diagram](../wiki/images/diagram.png)

#### 4. 效果对比