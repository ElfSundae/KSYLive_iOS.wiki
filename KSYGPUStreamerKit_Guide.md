# KSYGPUStreamerKit 使用说明
KSYGPUStreamerKit 主要是将本SDK推流提供的组件化API组合到一起，将模块连接的底层工作屏蔽掉了。    
同时提供了一些添加水印等工具功能。

## kit类中的子模块
为了避免API重复封装，使用KSYGPUStreamerKit时，一些比较少用的操作还是通过其内部的组件成员进行的。
* 视频采集相关的属性查询和操作可以通过 kit.vCapDev 进行
* 音频采集相关的属性查询和操作可以通过 kit.aCapDev 进行
* 图像处理相关的滤镜，可以通过 kit.filter 进行，kit.filter 是通过 kit.setupFilter设置进来的
* 预览相关的，可以通过 kit.preview进行
* 背景音乐相关，可以通过 kit.bgmPlayer 
* 混音相关操作，可以通过 kit.aMixer
* 图像混合的相关操作，可以通过 kit.vMixer
* 推流相关的操作, 可以通过 kit.streamerBase 进行

## kit类使用示例
* 先构造kit类的实例
```
KSYGPUStreamerKit * kit = [[KSYGPUStreamerKit alloc] initWithDefaultCfg];
```
此时kit类已经配置好了一系列的默认参数，如果默认参数不能满足要求，可以再启动采集和推流前修改即可。

* 启动采集
```
[kit startPreview:self.view];
```

* 启动推流
```
NSString *rtmpSrv  = @"rtmp://test.uplive.ksyun.com/live/888";
NSURL* _hostURL = [[NSURL alloc] initWithString:rtmpSrv];
[kit.streamerBase startStream:_hostURL];
```

* 停止推流
```
[kit.streamerBase stopStream];
```

* 停止采集
```
[kit.streamerBase stopPreview];
```