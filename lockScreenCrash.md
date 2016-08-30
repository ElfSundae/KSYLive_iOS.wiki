## 1. 问题描述
  正确集成金山SDK到自己的项目中，能过成功实现预览和推流功能，在切换到后台（点击home、锁屏等），会偶现crash。
## 2. 改善方法
  ```
在
  ```
   
## 2. 使用示例
* 用户选择一个中意的美白滤镜，如果设置为nil，则为关闭滤镜
```
 _filter = [[KSYGPUBeautifyPlusFilter alloc] init];
```
* 设置滤镜
```
[_kit setupFilter:_filter];
```
## 3. 性能说明
测试说明
* 温度取值摄像头下方
* 设备为iphone6s iOS 9.3
* 采集配置：分辨率360p、帧率15fps、码率500kbps、gop 3s