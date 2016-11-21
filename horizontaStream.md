## 横屏推流

### demo设置
默认横屏推流设置

![horizontaStream1](images/horizontaStream1.png)

若想横屏推流，我们选择图中的 Landscape Left 和 Landscape Right 就行

### 接口说明
控制横屏推流的接口位于kit类中，videoOrientation具体实现请见开源代码[KSYGPUStreamerKit.m](https://github.com/ksvc/KSYLive_iOS/blob/master/source/KSYGPUStreamerKit.m)。

如果需要横屏推流，直接做如下配置：
```
_kit.videoOrientation = UIInterfaceOrientationLandscapeLeft;
```
> 如果此时摄像头方向不是UIInterfaceOrientationLandscapeLeft，则会产生旋转。

一般情况，推荐摄像头处于横屏时，使用如下配置：
```
_kit.videoOrientation = [[UIApplication sharedApplication] statusBarOrientation];;
```