### 分辨率进阶设定
当客户需要对原始的音视频数据进行自定义处理时。
### 分辨率进阶设定
* 原始视频数据回调，是直接将KSYGPUCamera类的回调数据转发出来的。   
```
    _kit.videoProcessingCallback = ^(CMSampleBufferRef sampleBuffer){
        processVideo(sampleBuffer);
    };
```
* 美颜后的视频数据回调
```
    _kit.audioProcessingCallback =^(CMSampleBufferRef sampleBuffer){
        processAudio(sampleBuffer);
    };
```
 

回调的samplebuffer 是未经过任何处理的原始数据。
注意： 请尽量限制回调函数的处理时间，太长会导致卡顿。