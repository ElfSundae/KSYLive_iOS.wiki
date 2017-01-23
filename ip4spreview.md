### iPhone4s 预览黑边问题说明

当预览分辨率与屏幕分辨率不一致时，将导致预览黑边情况出现。
当前配置信息：
```
_kit.capPreset = AVCaptureSessionPreset640x480;
_kit.previewDimension = CGSizeMake(640, 360);
_kit.streamDimension = CGSizeMake(640, 360);
```

iPhone4s上预览效果如下所示，左右出现黑边：
![640x360](images/ip4s/ip4spreview-640x360.png)
#### 问题分析
* 摄像头输出分辨率
当前摄像头输出分辨率是640x480，宽高比为6:4。
* 预览分辨率
当前设置的预览分辨率是640x360，宽高比为16:9。

由于摄像头输出的分辨率和预览分辨率不一致，此时会引入裁剪，将摄像头输出的内容裁剪为16:9。具体请参考：

[分辨率进阶设定](https://github.com/ksvc/KSYLive_iOS/wiki/customOutputSize)

以上设置只会引入画面裁剪。

* 屏幕分辨率
iPhone4s屏幕分辨率960x640，宽高比为6:4。
此时预览分辨率和屏幕分辨率不一致。

* 预览填充方法
   - kGPUImageFillModeStretch，不保持宽高比拉伸填充view，会保持全view填充，但是会失去原始宽高比
   - kGPUImageFillModePreserveAspectRatio, 保持宽高比填充，会出现黑边情况(如果背景色是黑色的话)
    kGPUImageFillModePreserveAspectRatioAndFill     // Maintains the aspect ratio of the source image, zooming in on its center to fill the view

kGPUImageFillModePreserveAspectRatio
/Users/fpzeng/workdir/ksyun/github/GPUImage/framework/Source/iOS/GPUImageView.h:20:/** The fill mode dictates how images are fit in the view, with the default being kGPUImageFillModePreserveAspectRatio

![540x360](images/ip4s/ip4spreview-640x360.png)

![640x360fill](images/ip4s/ip4spreview-640x360fill.png)