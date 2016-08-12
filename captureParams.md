# 配置采集相关参数
由于提供了两种层次的接口，使用kit类的配置和使用组件化的配置API稍微有一点不同。
* [通过kit类配置](#通过kit类配置采集相关参数)
* [通过KSYGPUCamera类配置](#通过底层类配置采集相关参数)

***    

## 通过kit类配置采集相关参数
与采集相关的参数，目前开放的接口主要是：
* [前后摄像头](#前后摄像头)：一般iOS设备有前后两个摄像头，kit类可以设定启动采集时的默认摄像头，默认值为前置摄像头；
* [采集分辨率/推流分辨率](#分辨率)：kit类的采集分辨率和推流分辨率可以分别进行设置，默认值都为KSYVideoDimension_4_3__640x360；
* [采集帧率](#采集帧率) ：采集n帧每秒，默认值为15帧；
* [画面朝向](#画面朝向) ：横屏还是竖屏，请保证与界面的朝向一致，默认为竖直方向；
* [音频采集是否被打断](#音频采集是否被打断)，默认为YES；
* [原始采集数据回调](#原始采集数据回调)；

demo中请参见setCaptureCfg方法
***  
## 前后摄像头
kit的cameraPosition属性，在开始采集前有效。   
通过设置该属性来指定，启动采集时使用哪个摄像头。   
启动采集之后，通过kit的switchCamera方法 来切换不同的摄像头。
```
   kit.cameraPosition = AVCaptureDevicePositionBack;（前置／后置）
   [kit switchCamera];
```
## 分辨率
视频分辨率，也就是图像的宽高或者说尺寸，在kit类中提供了KSYVideoDimension类型来指定分辨率的大小.

* 采集分辨率: 是指摄像头采集到的画面的分辨率, 作为数据的源头决定了, 后续画面质量的上限
* 预览分辨率: 是指将采集的画面放到主播预览视图的分辨率, kit类中预览分辨率与采集分辨率一致
* 推流分辨率: 是指送入到视频压缩并发送到服务器上去的视频的分辨率, 也就是其他观众能看到的画面的分辨率

在启动预览前，给kit.videoDimension赋值, 来设置采集分辨率。
KSYVideoDimension 提供了两类尺寸：
* 常用分辨率，比如，KSYVideoDimension_16_9__960x540和KSYVideoDimension_16_9__640x360。
* 自定义分辨率， KSYVideoDimension_UserDefine_Scale/Crop.

如果指定自定义分辨率，则还要通过 kit.videoDimensionUserDefine 说明需要的自定义分辨率的具体数值。例如：
```
    kit.videoDimension = KSYVideoDimension_UserDefine_Crop;
    kit.videoDimensionUserDefine = CGSizeMake(640, 360);
```
注意： 如果尺寸的宽高比例与屏幕宽高比例不一致，会出现填黑边的情况。

### 采集/推流 分辨率 **一致** (主播和观众看到的画面质量一致)
* 将 kit的 bCustomStreamDimension 属性置为NO
* 此时仅仅videoDimension有效, 而 streamDimension无效
* 则观众端的画面质量损失仅仅是因为视频压缩

### 采集/推流 分辨率 **不一致** (主播和观众看到的画面质量不同)
* 将 kit的 bCustomStreamDimension 属性置为YES
* videoDimension和streamDimension分别设置为不同的值
* 则屏幕上预览的为videoDimension指定的分辨率
* 观众看到的是streamDimension指定的分辨率
* 注意: 如果streamDimension大于videoDimension, 观众看到的画面质量并不一定更好,因为数据源的尺寸决定了质量的上限

## 采集帧率
采集帧率就是每秒采集和编码的视频帧数，建议软编时，设置为15fps左右，硬编码可以设置为24fps。设置过高容易导致设备发热严重。
```
    kit.videoFPS = 15;
```
## 画面朝向
画面朝向描述的是横屏还是竖屏，需要与UI朝向一致，否则会出现画面缺失的情况。
```
    UIInterfaceOrientation orien = [[UIApplication sharedApplication] statusBarOrientation];
    [kit setVideoOrientationBy:orien];
```
## 音频采集是否被打断
音频采集是否被打断主要是说，在直播过程中，如果启动了其他音乐播放器，音频采集是停止还是继续。 建议设置为NO。

## 原始采集数据回调
kit类的原始音视频数据回调，是直接将KSYGPUCamera类的回调数据转发出来的。   
```
    _kit.videoProcessingCallback = ^(CMSampleBufferRef sampleBuffer){
        processVideo(sampleBuffer);
    };
    _kit.audioProcessingCallback =^(CMSampleBufferRef sampleBuffer){
        processAudio(sampleBuffer);
    };
```
回调的samplebuffer 是未经过任何处理的原始数据。
注意： 请尽量限制回调函数的处理时间，太长会导致卡顿。

***

## 通过底层类配置采集相关参数
采集的底层类是指 KSYGPUCamera类， 大部分采集的属性都跟kit类设置的一样，下面主要列举不同的地方

* 前后摄像头，KSYGPUCamera需要在创建类的初始化时传入摄像头参数
* 采集分辨率，KSYGPUCamera类只支持iOS提供的原生支持的分辨率， 需要在启动的时候传入参数
具体原生支持的分辨率请参阅[相关文档](https://developer.apple.com/library/ios/documentation/AVFoundation/Reference/AVCaptureSession_Class/#//apple_ref/doc/constant_group/Video_Input_Presets)

```
   KSYGPUCamera *   capDev;
   capDev = [[KSYGPUCamera alloc] initWithSessionPreset:AVCaptureSessionPreset640x480
                                         cameraPosition:AVCaptureDevicePositionBack];
```
* 推流分辨率, 可以通过修改 KSYGPUPicOutput的属性来指定

```
    KSYGPUPicOutput    * picOutput;
    // 与采集分辨率一致:
    picOutput.bCustomOutputSize = NO;
    // 与采集分辨率不同:
    CGSize sz = CGSizeMake(640, 360);
    picOutput.bCustomOutputSize = YES;
    picOutput.outputSize = rect.size;
```