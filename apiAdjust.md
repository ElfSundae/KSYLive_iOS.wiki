## 接口变动历史
### 1. v1.7.0
* release note: https://github.com/ksvc/KSYLive_iOS/releases/tag/v1.7.0  

#### 1.1 新增接口  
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
使用方法：
#### 1.2 删除接口  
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
* 在V1.7.0之前采集接口
```
/**
 @abstract   获取开始推流后的采集设备

 @discussion 通过该指针可以对摄像头进行操作
 */
@property (nonatomic, readonly) KSYGPUCamera*   capDev;
```
* 在1.7.0及以后
```
/**
 @abstract   视频采集设备

 @discussion 通过该指针可以对摄像头进行操作 (操作接口参见GPUImage)
 */
@property (nonatomic, readonly) KSYGPUCamera       *vCapDev;

/**
 @abstract  音频采集设备 Audio Unit 音频采集
 */
@property (nonatomic, readonly) KSYAUAudioCapture      *aCapDev;
```
### 2. v1.7.1
* release note: https://github.com/ksvc/KSYLive_iOS/releases/tag/v1.7.1  

#### 2.1 新增接口  
#### 2.2 删除接口  
#### 2.3 调整接口  
  