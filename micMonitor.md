## 耳返
当主播想要从耳机中听到自己的声音时，可以开启耳返。

一般使用在主播开启背景音伴奏，主播戴上耳机，随着伴奏唱歌唱歌，可以从耳机中实时听到融合了背景音和自己歌声的声音。

是否播放采集的声音，请配置AUAudioCapture属性
```
@property(nonatomic, assign) BOOL bPlayCapturedAudio;
```
### 外放时
当主播手机处于外放时，需要把背景音track的混音关闭掉，同时把耳返关闭掉。

```
  [_kit.aMixer setTrack:_kit.bgmTrack enable: NO];
  _kit.aCapDev.bPlayCapturedAudio = NO;
```

### 插耳机时
只在插上耳机的时候，执行背景音track的混音和耳返。
```
   [_kit.aMixer setTrack:_kit.bgmTrack enable: YES];
  _kit.aCapDev.bPlayCapturedAudio = YES;
```
主播插上耳机后，不通过外放麦克风录入背景音，可以获得很好的混音效果。

### 详细使用说明
相关使用说明请见[AUAudioCapture](https://github.com/ksvc/KSYLive_iOS/wiki/AUAudioCapture)