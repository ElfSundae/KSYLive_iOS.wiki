# 金山云实时通话使用指南
当前支持一对一连麦，一对多连麦处于开发中。
rtcStreamer类负责底层传输。
kit类负责渲染。

##1：鉴权
### 1.1配置鉴权参数
```   
    //设置ak/sk鉴权信息,请联系技术支持拿到
    _kit.rtcSteamer.authString = @"http://127.0.0.1:6000?accesskey=D8uDWZ88ZK8/eZHmRm&expire=1470212584&nonce=wybR8MEyhOpALCGh7xg17R5ejDrtk0&public=0&uniqname=apptest&signature=uFByPHHUKbszXR2t5NAuoUgTw%3D";
    //设定公司后缀
    _kit.rtcSteamer.uniqName = @"apptest";
    //配置自己的id,作为唯一标示
    _kit.rtcSteamer.localUserId =@"10";
```
### 1.2发起注册
`
int ret = [_kit.rtcSteamer registerRTC];
`
### 1.3通过rtcstreamer的回调函数监控状态
`
@property (nonatomic, copy)void (^onRegister)(int status);
`
## 2:发起呼叫（主播测）
### 2.1：配置音视频参数
`
    //设置音频采样率
    _kit.rtcSteamer.sampleRate = 44100;
    //设置视频帧率
    _kit.rtcSteamer.videoFPS = 15;
    //是否打开rtc的日志
    _kit.rtcSteamer.openRtcLog = YES;
    //设置对端视频的宽高
    _kit.rtcSteamer.scaledWidth = 240;
    _kit.rtcSteamer.scaledHeight = 320;
    //设置rtc传输的码率
    _kit.rtcSteamer.AvgBps = 128000;
    _kit.rtcSteamer.MaxBps = 128000;
`
### 2.2：发起呼叫
NOTE:远端id的获取，需要客户自己保证，SDK不获取。
`
-(int) startCall:(NSString*) remoteid;
`