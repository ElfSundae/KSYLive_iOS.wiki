#特色功能
## 1.用户可自定义丰富的回调函数
kit类定义了一些默认的回调函数
### 1.1 注册成功的回调
```
@property (nonatomic, copy)void (^onRegister)(int status);
```
kit类没有默认回调。

### 1.1 对端数据音频回调
```
@property (nonatomic, copy)RTCVoiceDataBlock voiceDataBlock;
```
kit默认回调:
```
-(void) defaultRtcVoiceCallback:(uint8_t*)buf
                            len:(int)len
                            pts:(uint64_t)ptsvalue;
```
### 1.2 对端数据视频回调
```
@property (nonatomic, copy)RTCVideoDataBlock videoDataBlock;
```
kit默认回调:
```
-(void) defaultRtcVideoCallback:(CVPixelBufferRef)buf;
```