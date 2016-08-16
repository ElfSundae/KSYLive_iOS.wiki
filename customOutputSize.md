### 分辨率进阶设定
#### 1. 目的
如何让主播愿意用你的直播平台，那就是她(他、它)看起来更美，不是吗？因此我们让主播的手机呈现出来分辨率更高的图像，这样主播就会爱上你的直播平台，但是如果将这样高分辨率的视频推出去，那么对于带宽的要求就比较高，因此我们可以将分辨率稍微低一些的图像推出去，这样可以降低一些带宽的压力。
#### 2. 使用说明
自定义推流分辨率类KSYGPUPicOutput，通过此类我们可以设置推流视频的分辨率
```
初始化：_yuvOutput =[[KSYGPUPicOutput alloc] init];
```
```
开启自定义功能：_yuvOutput.bCustomOutputSize = YES;
```
```
设置推流分辨率：
-(void)setDimension:(KSYVideoDimension)dim{
    CGSize sz;
    if ( dim == KSYVideoDimension_16_9__640x360){
         sz = CGSizeMake(640, 360);
    }
    else if ( dim == KSYVideoDimension_16_9__960x540){
        sz  = CGSizeMake(960, 540);
    }
    else if ( dim == KSYVideoDimension_16_9__1280x720){
        sz  = CGSizeMake(1280, 720);
    }
    else if ( dim == KSYVideoDimension_4_3__640x480){
        sz  = CGSizeMake(640, 480);
    }
    CGRect rect = {{0,0}, sz};
    rect = [ self getRectByOrientaion:rect];
    _yuvOutput.outputSize = rect.size;
}
```
```
// 根据UI的朝向 , 决定是否需要宽高对调
// 假设输入的都是横屏方式 (wdt> hgt)
- (CGRect) getRectByOrientaion: (CGRect)rect {
    UIInterfaceOrientation orien = [[UIApplication sharedApplication] statusBarOrientation];
    if (orien == UIInterfaceOrientationPortrait ||
        orien == UIInterfaceOrientationPortraitUpsideDown) {
        CGPoint pt = CGPointMake(rect.origin.y, rect.origin.x);
        CGSize  sz = CGSizeMake(rect.size.height, rect.size.width);
        rect.origin = pt;
        rect.size   = sz;
    }
    return rect;
}
```
```
将_yuvOutput添加到GPUImage传递链上：
[self.capture addTarget:_yuvOutput];//传递链：GPUImageVideoCamera -> GPUImageXXXFilter-> GPUImageView(预览分辨率的视频)
                                                                      ｜
                                                                KSYGPUPicOutput -> KSYStreamerBase(推流的分辨率)
```
```
将处理过的像素数据通过编码和推流模块发送出去：
    __weak KSYBlockDemoVC * vc = self;
    _yuvOutput.videoProcessingCallback = ^(CVPixelBufferRef pixelBuffer, CMTime timeInfo ){
        [vc.streamerBase processVideoPixelBuffer:pixelBuffer timeInfo:timeInfo];
    };
```
#### 3. 资源占用
|配置类型 |预览360P，推流360P| 预览720P，推流360P|
| :---: | :---:| :---:|
|CPU占用|![SEQ](http://ksvc.github.io/KSYLive_iOS/html/img/demotion360CpuUse.png)|![SEQ](http://ksvc.github.io/KSYLive_iOS/html/img/demotion720CpuUse.png)|
|GPU占用|![SEQ](http://ksvc.github.io/KSYLive_iOS/html/img/demotion360GpuUse.png)|![SEQ](http://ksvc.github.io/KSYLive_iOS/html/img/demotion720GpuUse.png)|
#### 4. 效果对比
|预览360P| 预览720P|
| :---:| :---:|
|![SEQ](http://ksvc.github.io/KSYLive_iOS/html/img/360P.png)|![SEQ](http://ksvc.github.io/KSYLive_iOS/html/img/360P.png)|
