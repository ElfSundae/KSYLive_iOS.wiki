### 客户数据回调
* 原始视频数据回调，是直接将KSYGPUCamera类的回调数据转发出来的。   
```
    _kit.videoProcessingCallback = ^(CMSampleBufferRef sampleBuffer){
        processVideo(sampleBuffer);
    };
```
* 美颜后的视频数据回调
```
    _kit.picOutput.videoProcessingCallback = ^(CVPixelBufferRef pixelBuffer, CMTime timeInfo ){
        processVideo(sampleBuffer,timeInfo);
    };
```
 * 原始音频数据回调，是直接将KSYGPUCamera类的回调数据转发出来的。 
```
    _kit.audioProcessingCallback = ^(CMSampleBufferRef sampleBuffer){
        processVideo(sampleBuffer);
    };
```
* 处理后的音频数据回调
```
    _kit.audioMixer.videoProcessingCallback = ^(CMSampleBufferRef sampleBuffer){
        processVideo(sampleBuffer);
    };
```
注意： 请尽量限制回调函数的处理时间，太长会导致卡顿。