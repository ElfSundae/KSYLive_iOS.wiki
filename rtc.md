# 金山云实时通话使用指南

##金山连麦原理介绍
```
1.主播（A）与辅播（B）之间进行实时通信
A和B实时通信延时时间在200ms之内，A和B之间直接推送和接受对方的音视频；A推送给B的视频数据和接受B的视频数据均可以进行宽高比的缩小，从而减少带宽和发热量；
主播的上行带宽＝（1+连麦人数＊宽高缩放系数）＊码率；
主播的下行带宽＝（连麦人数＊宽高缩放系数）＊码率；
A和B显示画面一致：大窗主播（A）视频和小窗辅播（B）视频。

2.主播（A）将自己和辅播（B）音视频混流推送给其他观众
观众观看画面和A、B一致：大窗主播（A）视频和小窗辅播（B）视频；
主播可对小窗口的大小和位置进行调整。
```

当前支持一对一连麦，一对多连麦处于开发中。
rtcStreamer类负责底层传输。
kit类负责渲染。
##1：注册
### 1.1配置鉴权信息
具体参见[鉴权逻辑](https://github.com/ksvc/KSYLive_iOS/wiki/%E9%89%B4%E6%9D%83)

### 1.2发起注册
```
int ret = [_kit.rtcSteamer registerRTC];
```
## 2:发起呼叫
### 2.1：配置音视频参数
```
    //设置音频采样率
    _kit.rtcSteamer.sampleRate = 44100;
    //设置视频帧率
    _kit.rtcSteamer.videoFPS = 15;
    //是否打开rtc的日志
    _kit.rtcSteamer.openRtcLog = YES;
    //设置发送给对端视频的宽高
    _kit.rtcSteamer.scaledWidth = 240;
    _kit.rtcSteamer.scaledHeight = 320;
    //设置rtc传输的码率
    _kit.rtcSteamer.AvgBps = 128000;
    _kit.rtcSteamer.MaxBps = 128000;
```
### 2.2：发起呼叫
remoteid就是对端指定的localid。
```
-(int) startCall:(NSString*) remoteid;
```
## 3：应答呼叫
### 3.1：配置音视频参数（参看2.1）
### 3.2：应答呼叫
应答方会收到onincomingcall回调，具体函数参看[incomingcall回调函数](https://github.com/ksvc/KSYLive_iOS/wiki/%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3)
```
[_kit.rtcSteamer answerCall];
```
## 4：连麦建立
### 4.1：连麦建立成功

oncallstart回调触发，返回status状态，如果为200则为建立成功。
kit类默认会初始化小窗口，小窗口的大小，是否显示自己可以通过参数配置。具体函数参看[kit类默认的oncallstart回调](https://github.com/ksvc/KSYLive_iOS/wiki/%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3)

### 4.2：连麦数据传输
kit类会自动发送音视频数据，并对收到的音视频数据进行混音和视频融合处理。具体函数参看[kit类默认的音频回调，视频回调](https://github.com/ksvc/KSYLive_iOS/wiki/%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3)

## 5：连麦断开
```
[_kit.rtcSteamer stopCall];
```
kit类提供默认的断开回调，具体函数参看[kit类默认的断开回调](https://github.com/ksvc/KSYLive_iOS/wiki/%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3)
## 6：反注册
```
[_kit.rtcSteamer unRegisterRTC];

```

# 特色功能
## 纯语音连麦
只需要设置一个mutevideo属性
```
@property (nonatomic, assign) BOOL muteVideo;

```
## 节约带宽
可自定义连麦发送视频的宽高，建议为16：9
```
    _kit.rtcSteamer.scaledWidth = 240;
    _kit.rtcSteamer.scaledHeight = 320;
```
## 小窗口移动
可以指定小窗口显示自己还是别人的图像，可以自定义位置，并可以动态更改
```
 [_kit setWinRect:new_rect];
```