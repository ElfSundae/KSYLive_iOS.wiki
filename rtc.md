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
##1：鉴权(主播端）
### 1.1配置鉴权参数
```   
    //设置鉴权信息,域名＋鉴权串形式，域名使用rtc.vcloud.ks-live.com:6000，鉴权串请客户在自己的appserver生成。
    _kit.rtcSteamer.authString = @"http://rtc.vcloud.ks-live.com:6000?accesskey=D8uDWZ88ZK8/eZHmRm&expire=1470212584&nonce=wybR8MEyhOpALCGh7xg17R5ejDrtk0&public=0&uniqname=apptest&signature=uFByPHHUKbszXR2t5NAuoUgTw%3D&uid＝1000";
    //设定公司后缀
    _kit.rtcSteamer.uniqName = @"apptest";
    //配置自己的id,作为唯一标示
    _kit.rtcSteamer.localId =@"10";
```
### 1.2发起注册
`
int ret = [_kit.rtcSteamer registerRTC];
`
### 1.3通过回调函数监控状态
`
@property (nonatomic, copy)void (^onRegister)(int status);
`
### 1.4鉴权信息参数说明：
```
accesskey: 公钥，长度为20个字符的ASCII字符串，由金山云颁发，与私钥成对。与直播服务使用的相同。
uniqname: 由金山云颁发，用于唯一标识客户身份。
expire:签名的过期时间，Linux UTC标准时间戳，如1141889120，超过此时间的URL将无法使用
public:表示流的公开或私密，默认值为1即为公开，值为0表示私密
nonce:可选，随机数
uid:本地id的信息
signature:生成的签名(需要uid字段）具体算法参考：http://v.ksyun.com/doc.html#/doc/livesdk.md
```

##2：鉴权(辅播端）
注意：辅播的鉴权必须要在主播完成之后进行，因为必须知道主播的domian信息，可以通过appserver告诉辅播
```   
    //域名＋鉴权串＋domain形式，域名使用rtc.vcloud.ks-live.com:6000，鉴权串请客户在自己的appserver生成，domain信息为主播的domain
    _kit.rtcSteamer.authString = @"http://rtc.vcloud.ks-live.com:6000?accesskey=D8uDWZ88ZK8/eZHmRm&expire=1470212584&nonce=wybR8MEyhOpALCGh7xg17R5ejDrtk0&public=0&uniqname=apptest&signature=uFByPHHUKbszXR2t5NAuoUgTw%3D&uid＝1000&domain＝129.23.2.3";
    //设定公司后缀
    _kit.rtcSteamer.uniqName = @"apptest";
    //配置自己的id,作为唯一标示
    _kit.rtcSteamer.localId =@"11";
```
### 2.2发起注册
`
int ret = [_kit.rtcSteamer registerRTC];
`
### 2.3通过回调函数监控状态
`
@property (nonatomic, copy)void (^onRegister)(int status);
`
## 3:发起呼叫（主播测）
### 3.1：配置音视频参数
```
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
```
### 3.2：发起呼叫
NOTE:远端id的获取，需要客户自己保证，SDK不获取。
```
-(int) startCall:(NSString*) remoteid;
```
## 4：应答呼叫（辅播测）
### 4.1：配置音视频参数（参看2.1）
### 4.2：监听incoming回调
```
//显示呼叫方的url
@property (nonatomic, copy)void (^onCallInComing)(char* remoteURI);
```
### 4.3：应答呼叫
```
[_kit.rtcSteamer answerCall];
```
## 5：连麦建立
### 5.1：连麦建立成功

callstarted回调触发，返回status状态，如果为200则为建立成功，这里kit类提供画中画渲染接口，
可以指定小窗口的大小，已经显示自己的图像还是对端的图像。

```
_kit.rtcSteamer.onCallStart =^(int status){
            if(status == 200)
            {
            [weak_kit defaultOnCallStartCallback:CGRectMake(0.6, 0.6, 0.3, 0.3)
                                     selfinfront:NO];
            [weak_demo statEvent:@"onCallStart callback" result:status];
            }
        };
```
### 5.2：连麦数据传输
kit类会自动发送音视频数据，并对收到的音视频数据进行混音和视频融合处理，收到对端数据提供2个回调voiceDataBlock，videocallback，
kit类提供defaultRtcVoiceCallback，defaultRtcVideoCallback，用户如果需要做处理，可以在这个基础上，自己添加新逻辑。
```
    _kit.rtcSteamer.videoDataBlock=^(CVPixelBufferRef buf){
        [weak_kit defaultRtcVideoCallback:buf];
    };
    _kit.rtcSteamer.voiceDataBlock=^(uint8_t* buf,int len,uint64_t ptsvalue){
        [weak_kit defaultRtcVoiceCallback:buf len:len pts:ptsvalue];
    };
```
## 6：连麦断开
### 6.1：断开
```
[_kit.rtcSteamer stopCall];
```
### 6.2：监听断开回调
```
@property (nonatomic, copy)void (^onCallStop)(int status);
```
## 7：反注册
### 7.1:发起
```
[_kit.rtcSteamer unRegisterRTC];

```
### 7.2:监听反注册回调
```
@property (nonatomic, copy)void (^onUnRegister)(int status);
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