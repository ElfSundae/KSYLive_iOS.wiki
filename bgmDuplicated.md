### 背景音重复录制

当使用背景音功能时，外放出背景音后，会被麦克风重复录制。此时背景音仍然在被混音，会出现背景音的重叠，影响用户感受。

#### 外放时
当主播手机处于外放时，需要把背景音track的混音关闭掉。

```
  [_kit.aMixer setTrack:_kit.bgmTrack enable: NO];

```
此时，也需要把耳返功能关闭掉：
```
  _kit.aCapDev.bPlayCapturedAudio = NO;
```

#### 插耳机时
只在插上耳机的时候，执行背景音track的混音
```
    [_kit.aMixer setTrack:_kit.bgmTrack enable: YES];
```
主播插上耳机后，不通过外放麦克风录入背景音，可以获得很好的混音效果。

同时，主播插耳机的时候，可以开启耳返，获得在耳机中听到融合了背景音和自己嗓音的声音。
```
  _kit.aCapDev.bPlayCapturedAudio = YES;
```
