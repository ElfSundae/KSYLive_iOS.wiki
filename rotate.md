## 如何实现转屏时保持推流预览视图_previewView与手机相对静止

在iOS中横竖屏旋转存在比较多的方案，该方案是一种让预览视图与手机相对静止的方案，用户体验会比较好，具体效果请参考2.0.3之后的demo

### 1. 实现思路

* 无论横屏还是竖屏，默认app方向是portrait，建议使用UINavigationController

* 

### 2. 示例代码

其中全屏预览所在控制器为streamerVC，悬浮窗所在控制器为floatVC，推流对象为streamerKit

* 在全屏显示控制器对象streamerVC中:

> 创建推流对象streamerKit，以及悬浮窗floatVC，并将streamerVC设置给floatVC，以便在floatVC中使用推流对象streamerKit



* 在悬浮窗控制器floatVC中:

> 创建悬浮窗（GPUImageView）并设置好布局大小，并该视图设置为StreamerKit. vPreviewMixer新target

