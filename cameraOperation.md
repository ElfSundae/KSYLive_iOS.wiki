# 摄像头相关操作
本SDK中将一些常用的操作封装了API，比如切换前后摄像头，闪光灯等。  
而一些进阶的操作，则可以通过获取iOS系统的摄像头对象，然后调用系统API完成。   
一些常见的需求可以在demo中找到实现的样例代码。

## 切换前后摄像头
```
- (BOOL) switchCamera;
```
当切换不成功时，会返回NO。切换不成功的情况主要是，当配置的参数，另一个摄像头不支持时。  
比如： 有的设备上， 前置摄像头要弱于后置，高分辨率，仅仅后置摄像头支持。当设置高分辨率时，无法从后置切换至前置。

## 开关闪光灯
```
- (BOOL) isTorchSupported;
- (void) toggleTorch;
```   
注意需要判断是否支持闪光灯，通常只有后置摄像头支持闪光灯。

## 获取摄像头对象
使用kit类时，可以通过如下方法获取摄像头对象
```
AVCaptureDevice *dev =[ kit getCurrentCameraDevices];
```
如果使用底层类，则可以通过KSYGPUCamera的inputCamera属性来获取摄像头对象。
获得 inputCamera 之后可以参考[Apple的文档](https://developer.apple.com/library/mac/documentation/AVFoundation/Reference/AVCaptureDevice_Class/)。

下面是一些常用的对摄像头操作的方法

## 设置摄像头的对焦位置 （对焦）
* 首先通过[一定的方法](#获取用户点击屏幕位置处坐标的示例代码)获得用户在取景画面上点击的位置。
* 通过调用AVCaptureDevice的setFocusPointOfInterest方法，可以改变对焦的位置。
```
    AVCaptureDevice *dev = _capDev.inputCamera;
    if ([dev isFocusPointOfInterestSupported] && [dev isFocusModeSupported:AVCaptureFocusModeAutoFocus]) {
        if ([dev lockForConfiguration:error]) {
            [dev setFocusPointOfInterest:point];
            [dev setFocusMode:AVCaptureFocusModeAutoFocus];
            [UIView animateWithDuration:1.0 animations:^{
                _foucsCursor.transform=CGAffineTransformIdentity;
            } completion:^(BOOL finished) {
                _foucsCursor.alpha=0;
                
            }];
            [dev unlockForConfiguration];
            return YES;
        }
    }
    return NO;
```

## 设置摄像头的焦距 （缩放）
模拟系统相机的双指缩放取景画面内容的操作。
* 添加双指缩放的动作，[示例代码](#添加缩放手势的响应函数)
* 修改采集设备的videoZoomFactor属性


***

### 获取用户点击屏幕位置处坐标的示例代码
```
 方法一：
 -(void)touchesBegan:(NSSet<UITouch *> *)touches withEvent:(UIEvent *)event{//得到触摸坐标值}
 -(void)touchesEnded:(NSSet<UITouch *> *)touches withEvent:(UIEvent *)event{//得到触摸坐标值}

 方法二：
 -(void)addTapGestureRecoginzer{
    UITapGestureRecognizer *tapGestureRecoginzer = [[UITapGestureRecognizer alloc]initWithTarget:self     action:@selector(tapOnScreen:)];
 }

 -(void)tapOnScreen:(UITapGestureRecognizer)recognizer{//得到触摸坐标值}
```


### 添加缩放手势的响应函数 
```
 -(void)addPinchGestureRecognizer{
    UIPinchGestureRecognizer *pinch = [[UIPinchGestureRecognizer alloc]initWithTarget:self action:@selector(pinchDetected:)];
 }
```