## 背景说明
如何使用金山云KSYLive_iOS库进行完成的H.265推流和播放？需要如下几个步骤。

### 配置推流端
1. 打开demo/KSYLiveDemo.xcodeproj工程，更改KSYLiveDemo Target配置。Build Settings->Search Paths->Framework Search Paths，将当前的../framework/live264更改为../framework/live265
1. 在KSYLiveDemo.xcodeproj工程中，修改KSYStreamerVC.m文件中_pubSession.videoCodec的属性值，由KSYVideoCodec_X264更改为KSYVideoCodec_QY265。

### 配置播放端
播放SDK直接支持H.265的点播和直播，请直接使用。