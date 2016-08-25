# 金山云实时通话使用指南
1##连麦主播模块图
![主播原理图](http://ks3-cn-beijing.ksyun.com/ksy.vcloud.sdk/rtc/rtc.png)

```
（主播和观众连麦模式）
1.辅播--RTP-->主播（音视频融合）-- RTMP-->观众。
2.主播--RTP-->辅播。

（主播和主播连麦模式）
1.主播B--RTP-->主播A（音视频融合）-- RTMP-->观众。
2.主播A--RTP-->主播B--RTMP-->观众。
```

当前支持一对一连麦，一对多连麦处于开发中。

2：连麦客户使用流程图
![使用流程图](http://ks3-cn-beijing.ksyun.com/ksy.vcloud.sdk/rtc/lianmai.png)
##2：主播注册
### 2.1配置鉴权信息
具体参见[鉴权逻辑](https://github.com/ksvc/KSYLive_iOS/wiki/%E9%89%B4%E6%9D%83)

### 2.2发起注册消息
```
[_kit.rtcSteamer registerRTC];
```
如果注册出错，可以在注册回调里得到错误码。

## 3:主播通知辅播注册
逻辑同2,该步骤需要客户通过APPserver完成。
如果这时候辅播还在播放器状态，请关闭播放器，切换到streamer，打开预览，不要推流，调用注册。

## 4:主播发起呼叫（也可以辅播发起）
### 4.1：配置音视频参数
具体参见[音视频参数](https://github.com/ksvc/KSYLive_iOS/wiki/%E9%9F%B3%E8%A7%86%E9%A2%91%E5%8F%82%E6%95%B0)
### 4.2：发起呼叫
remoteid就是对端指定的localid，依然可以在回调中得到错误码。
```
-(int) startCall:(NSString*) remoteid;
```
## 5：辅播会收到呼叫。
### 5.1：配置音视频参数
具体参见[音视频参数](https://github.com/ksvc/KSYLive_iOS/wiki/%E9%9F%B3%E8%A7%86%E9%A2%91%E5%8F%82%E6%95%B0)
### 5.2：应答呼叫
会收到onincomingcall回调，建议收到该回调后应答，在回调中得到错误码。
```
[_kit.rtcSteamer answerCall];
```
## 6：连麦建立
### 6.1：连麦建立成功

oncallstart回调触发，返回status状态，如果为200则为建立成功。为了方便使用，kit类提供默认的建立连接回调。

### 6.2：连麦数据传输

kit类会自动发送音视频数据，并对收到的音视频数据进行混音和视频融合处理。为了方便使用，kit类提供默认的融合处理回调。

## 7：连麦断开
任何一端发起都行。
```
[_kit.rtcSteamer stopCall];
```
kit类提供默认的断开回调。

## 8：反注册
注意，会销毁掉register时候生成的对象，建议放在dealloc函数。
```
[_kit.rtcSteamer unRegisterRTC];
```
## 9：拒绝连麦
```
[_kit.rtcSteamer rejectCall];

```
##10：特色功能
具体参看[连麦的特色功能](https://github.com/ksvc/KSYLive_iOS/wiki/%E7%89%B9%E8%89%B2%E5%8A%9F%E8%83%BD)