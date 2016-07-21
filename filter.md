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

## 效果示例
|KSYGPUBeautifyExtFilter |KSYGPUBeautifyFilter | KSYGPUBeautifyPlusFilter |
| :---: | :---:| :---:|
|![KSYGPUBeautifyExtFilter.png](http://120.132.75.127/download/beautify/KSYGPUBeautifyExtFilter.png)|![KSYGPUBeautifyFilter.png](http://120.132.75.127/download/beautify/KSYGPUBeautifyFilter.png)|![KSYGPUBeautifyFilter.png](http://120.132.75.127/download/beautify/KSYGPUBeautifyPlusFilter.png)|

|KSYGPUBeautifyProFilter |KSYGPUBeautifyProSharpenFilter | KSYGPUBeautifyProWhitenFilter |
| :---: | :---:| :---:|
|![KSYGPUBeautifyProFilter.png](http://120.132.75.127/download/beautify/KSYGPUBeautifyProFilter.png)|![KSYGPUBeautifyProSharpenFilter.png](http://120.132.75.127/download/beautify/KSYGPUBeautifyProSharpenFilter.png)|![KSYGPUBeautifyProWhitenFilter.png](http://120.132.75.127/download/beautify/KSYGPUBeautifyProWhitenFilter.png)|

|KSYGPUDnoiseFilter | 某椒 | 某客 |
| :---: | :---:| :---:|
|![KSYGPUDnoiseFilter.png](http://120.132.75.127/download/beautify/KSYGPUDnoiseFilter.png)|![xjiao.png](http://120.132.75.127/download/beautify/xjiao.png)|![xke.png](http://120.132.75.127/download/beautify/xke.png)|

