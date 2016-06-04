#介绍
  美颜是指对主播图片进行美白，磨皮等效果，目前SDK内置了4种美颜，美白磨皮效果都是默认的，不能进行动态修改。

# 使用示例
* 用户选择一个中意的美白滤镜，如果设置为nil，则为关闭滤镜
```
 _filter = [[KSYGPUBeautifyPlusFilter alloc] init];
```
* 设置滤镜
```
[_kit setupFilter:_filter];
```
* 4种滤镜效果
```
KSYGPUBeautifyExtFilter  白皙
KSYGPUBeautifyFilter   美白
KSYGPUDnoiseFilter    无磨皮美白
KSYGPUBeautifyPlusFilter 美白加强
```