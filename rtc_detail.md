用户可自定义丰富的回调函数
通过状态码，可以知道当前连麦的状态，而且对于一些复杂的回调，kit类定义了一些默认的回调函数，方便客户使用。
### 1.1 注册完成的回调（没有默认回调）
```
@property (nonatomic, copy)void (^onRegister)(int status);
```
### 1.2 反注册完成的回调（没有默认回调）
```
@property (nonatomic, copy)void (^onUnRegister)(int status);
```
### 1.3 连麦建立的回调
```
@property (nonatomic, copy)void (^onCallStart)(int status);
```
kit提供默认的回调:
主播会显示（0.6,0.6,0.3,0.3)大小的窗口，小窗口为辅播，大屏幕为自己。
辅播会显示（0.6,0.6,0.3,0.3)大小的窗口，小窗口为自己，大屏幕为主播。
```
-(void) defaultOnCallStartCallback:(CGRect)rect
                       selfinfront:(BOOL)selfinfront;
```
### 1.4 连麦停止的回调
```
@property (nonatomic, copy)void (^onCallStop)(int status);
```
kit提供默认的回调:
会默认关闭小窗口。
```
-(void) defaultOnCallStopCallback;
```
### 1.5 远端有呼叫到来的回调（没有默认回调）
```
@property (nonatomic, copy)void (^onCallInComing)(char* remoteURI);
```

### 1.6 对端数据音频回调
```
@property (nonatomic, copy)RTCVoiceDataBlock voiceDataBlock;
```
kit默认回调:
音频会进入混音器推送其他观众。
```
-(void) defaultRtcVoiceCallback:(uint8_t*)buf
                            len:(int)len
                            pts:(uint64_t)ptsvalue;
```
### 1.7 对端数据视频回调
```
@property (nonatomic, copy)RTCVideoDataBlock videoDataBlock;
```
kit默认回调:
视频会和主视频一起进行渲染。
```
-(void) defaultRtcVideoCallback:(CVPixelBufferRef)buf;
```
### 1.7 网络事件回调
监控网络事件，type==1为断网，type==2为网络恢复。
```
@property (nonatomic, copy)void (^onEvent)(int type, void* detail);
```