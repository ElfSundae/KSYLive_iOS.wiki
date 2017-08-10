## 噪声抑制(降噪)
金山云直播SDK支持对采集的声音进行降噪处理, 所谓降噪是指是对麦克风采集的声音进行处理, 将采集到的背景噪声过滤掉, 使主播的声音更清晰

金山云直播SDK支持4档不同强度的噪声抑制,可以根据具体场景选择对应[等级][1]. 比如在室内安静条件下可以选择比较温和的档次, 在嘈杂一点的环境中选择比较激进的档次.

降噪功能集成在了音频采集模块([KSYAUAudioCapture][2])中, 通过KSYAUAudioCapture的属性来开关和设置降噪等级
```
@property (nonatomic, assign) [KSYAudioNoiseSuppress][1] [noiseSuppressionLevel][4];
```

* 噪声抑制处理的等级(默认为[KSYAudioNoiseSuppress_HIGH][1])
* 设置为KSYAudioNoiseSuppress_OFF 可以关闭噪声抑制

要进一步了解降噪相关的只是可以参考[这里][3]

[1]:http://ksvc.github.io/KSYLive_iOS/doc/html/Constants/KSYAudioNoiseSuppress.html
[2]:http://ksvc.github.io/KSYLive_iOS/doc/html/Classes/KSYAUAudioCapture.html
[3]:http://www.jianshu.com/p/4bcf6ae4c478
[4]:http://ksvc.github.io/KSYLive_iOS/doc/html/Classes/KSYAUAudioCapture.html#//api/name/noiseSuppressionLevel
