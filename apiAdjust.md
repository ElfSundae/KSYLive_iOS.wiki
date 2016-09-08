## 接口变动历史
### 1. v1.7.0
* release note: https://github.com/ksvc/KSYLive_iOS/releases/tag/v1.7.0  

#### 1.1 新增接口  
* V1.7.0 and Later
```
/**
 @abstract   本次直播的目标场景 (默认为KSYLiveScene_Default)

 @discussion KSY内部会根据场景的特征进行参数调优,开始推流前设置有效
 */
@property (nonatomic, assign) KSYLiveScene              liveScene;
/**
 @abstract   视频编码性能档次 ( 默认为 KSYVideoEncodePer_LowPower)

 @discussion 视频质量和设备资源之间的权衡,开始推流前设置有效
 */
@property (nonatomic, assign) KSYVideoEncodePerformance videoEncodePerf;
```
#### 1.2 删除接口  
* V1.6.3 or early
```
/**
 @abstract   是否将视频数据送入streamer (默认为NO)

 @see streamer
 */
@property BOOL  bStreamVideo;

/**
 @abstract   是否将音频数据送入streamer (默认为YES)
 
 @see streamer
 */
@property BOOL  bStreamAudio;

```

#### 1.3 调整接口  

### 2. v1.7.1
* release note: https://github.com/ksvc/KSYLive_iOS/releases/tag/v1.7.1  

#### 2.1 新增接口  
#### 2.2 删除接口  
#### 2.3 调整接口  
  