# 金山云实时通话使用指南
##连麦主播模块图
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

##连麦客户使用流程图
![使用流程图](http://ks3-cn-beijing.ksyun.com/ksy.vcloud.sdk/rtc/lianmai.png)
##注册
### 配置鉴权信息
具体参见[鉴权逻辑](https://github.com/ksvc/KSYLive_iOS/wiki/%E9%89%B4%E6%9D%83)

### 发起注册消息
```
[_kit.rtcSteamer registerRTC];
```
如果注册出错，可以在注册回调里得到错误码。

## 发起呼叫
### 配置音视频参数
具体参见[音视频参数](https://github.com/ksvc/KSYLive_iOS/wiki/%E9%9F%B3%E8%A7%86%E9%A2%91%E5%8F%82%E6%95%B0)
### 发起呼叫
remoteid就是对端指定的localid，依然可以在回调中得到错误码。
```
-(int) startCall:(NSString*) remoteid;
```
## 应答呼叫
### 配置音视频参数
具体参见[音视频参数](https://github.com/ksvc/KSYLive_iOS/wiki/%E9%9F%B3%E8%A7%86%E9%A2%91%E5%8F%82%E6%95%B0)
### 应答呼叫
会收到onincomingcall回调，建议收到该回调后应答，在回调中得到错误码。
```
[_kit.rtcSteamer answerCall];
```
## 连麦建立

oncallstart回调触发,客户可以在这里指定渲染的方式，小窗口的位置，大小等信息。具体参考[回调函数](https://github.com/ksvc/KSYLive_iOS/wiki/%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3)

###连麦断开
```
[_kit.rtcSteamer stopCall];
```

## 反注册
注意，会销毁掉register时候生成的对象，建议放在dealloc函数。
```
[_kit.rtcSteamer unRegisterRTC];
```
## 拒绝连麦
```
[_kit.rtcSteamer rejectCall];

```
##特色功能
具体参看[连麦的特色功能](https://github.com/ksvc/KSYLive_iOS/wiki/%E7%89%B9%E8%89%B2%E5%8A%9F%E8%83%BD)