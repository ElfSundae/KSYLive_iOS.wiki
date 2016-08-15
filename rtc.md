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
注册属于异步操作，需要在[注册回调函数](https://github.com/ksvc/KSYLive_iOS/wiki/%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3)获得。
```
[_kit.rtcSteamer registerRTC];
```

## 2:呼叫端
### 2.1：配置音视频参数
具体参见[音视频参数](https://github.com/ksvc/KSYLive_iOS/wiki/%E9%9F%B3%E8%A7%86%E9%A2%91%E5%8F%82%E6%95%B0)
### 2.2：发起呼叫
remoteid就是对端指定的localid。
```
-(int) startCall:(NSString*) remoteid;
```
## 3：应答端
### 3.1：配置音视频参数
具体参见[音视频参数](https://github.com/ksvc/KSYLive_iOS/wiki/%E9%9F%B3%E8%A7%86%E9%A2%91%E5%8F%82%E6%95%B0)
### 3.2：应答呼叫
会收到onincomingcall回调，具体函数参看[incomingcall回调函数](https://github.com/ksvc/KSYLive_iOS/wiki/%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3)，建议收到该回调后应答。
```
[_kit.rtcSteamer answerCall];
```
## 4：连麦建立
### 4.1：连麦建立成功

oncallstart回调触发，返回status状态，如果为200则为建立成功。具体函数参看[kit类默认的oncallstart回调](https://github.com/ksvc/KSYLive_iOS/wiki/%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3)

### 4.2：连麦数据传输
kit类会自动发送音视频数据，并对收到的音视频数据进行混音和视频融合处理。具体函数参看[kit类默认的音频回调，视频回调](https://github.com/ksvc/KSYLive_iOS/wiki/%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3)

## 5：连麦断开
```
[_kit.rtcSteamer stopCall];
```
kit类提供默认的断开回调，具体函数参看[kit类默认的断开回调](https://github.com/ksvc/KSYLive_iOS/wiki/%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3)
## 6：反注册
注意，会销毁掉register时候生成的对象，建议放在dealloc函数。
```
[_kit.rtcSteamer unRegisterRTC];

```
## 7：拒绝连麦
```
[_kit.rtcSteamer rejectCall];

```
##8：特色功能
具体参看[连麦的特色功能](https://github.com/ksvc/KSYLive_iOS/wiki/%E7%89%B9%E8%89%B2%E5%8A%9F%E8%83%BD)