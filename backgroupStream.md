场景1：当主播在用手机直播的过程中不可避免的会收到通知、信息，或需要点击home键回到桌面的情况，或需要有锁屏的需求；
```
场景1:进入后台纯音频推流开关
开启后台纯音频推流：
_kit.capDev.bPauseCaptureOnNotice = YES；(默认开启YES)
关闭后台纯音频推流：
_kit.capDev.bPauseCaptureOnNotice = NO;
```