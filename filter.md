## 1. 介绍
  美颜是指对主播图片进行美白，磨皮等效果，目前SDK内置了7种美颜，部分美白磨皮效果都是默认的，不能进行动态修改。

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

|Filter Name|名称|CPU占用(开启前)|CPU占用(开启后)|GPU占用(开启前)|GPU占用(开启后)|设备温度（开启前）|设备温度（开启10mins后）|
| :---:| :---:| :---: | :---:| :---:|:---:| :---:|:---:|
|KSYGPUBeautifyExtFilter|白皙|21.85%|26.2%|20.4%|21.1%|30|32.4|
|KSYGPUBeautifyFilter|美白|21.85%|27.15%|20.4%|22.1%|30|30.1|
|KSYGPUDnoiseFilter|无磨皮美白|21.85%|25.7%|20.4%|25.4%|30|32.9|
|KSYGPUBeautifyPlusFilter|美白加强|21.85%|31.6%|20.4%|21.2%|30|32.7|
|KSYGPUBeautifyProFilter |新美颜|21.85%|21%|20.4%|22.7%|30|33.1|
|KSYGPUBeautifyProSharpenFilter |新锐化|	21.85%|	25.2%|20.4%|31.6%|30|33.1|
|KSYGPUBeautifyProWhitenFilter  |新美白	|21.85%|33.1%|20.4%|33.2%|30|32.8|

## 4. 效果示例
### 4.1 近景测试
|KSYGPUBeautifyExtFilter |KSYGPUBeautifyFilter | 
| :---: | :---:| 
|![KSYGPUBeautifyExtFilter.png](https://raw.githubusercontent.com/fpzeng/ksvc/master/beautify/201608/near/KSYGPUBeautifyExtFilter.png)|![KSYGPUBeautifyFilter.png](https://raw.githubusercontent.com/fpzeng/ksvc/master/beautify/201608/near/KSYGPUBeautifyFilter.png)|

|KSYGPUDnoiseFilter |KSYGPUBeautifyPlusFilter|
| :---: | :---: | 
|![KSYGPUDnoiseFilter.png](https://raw.githubusercontent.com/fpzeng/ksvc/master/beautify/201608/near/KSYGPUDnoiseFilter.png)|![KSYGPUBeautifyPlusFilter.png](https://raw.githubusercontent.com/fpzeng/ksvc/master/beautify/201608/near/KSYGPUBeautifyPlusFilter.png)|



|KSYBeautifyFaceFilter 50% | KSYBeautifyFaceFilter 100% |
|:---:|:---:|
|![KSYGPUBeautifyProSharpenFilter.png](https://raw.githubusercontent.com/fpzeng/ksvc/master/beautify/201608/near/KSYBeautifyFaceFilter_half.png)|![KSYGPUBeautifyProWhitenFilter.png](https://raw.githubusercontent.com/fpzeng/ksvc/master/beautify/201608/near/KSYBeautifyFaceFilter_all.png)|

| 某椒 | 某客 |
| :---: | :---:|
|![xjiao.png](https://raw.githubusercontent.com/fpzeng/ksvc/master/beautify/201608/near/huajiao.png)|![xke.png](https://raw.githubusercontent.com/fpzeng/ksvc/master/beautify/201608/near/inke.png)|

### 4.1 近景测试
|KSYGPUBeautifyExtFilter |KSYGPUBeautifyFilter | 
| :---: | :---:| 
|![KSYGPUBeautifyExtFilter.png](https://raw.githubusercontent.com/fpzeng/ksvc/master/beautify/201608/near/KSYGPUBeautifyExtFilter.png)|![KSYGPUBeautifyFilter.png](https://raw.githubusercontent.com/fpzeng/ksvc/master/beautify/201608/near/KSYGPUBeautifyFilter.png)|

|KSYGPUDnoiseFilter |KSYGPUBeautifyPlusFilter|
| :---: | :---: | 
|![KSYGPUDnoiseFilter.png](https://raw.githubusercontent.com/fpzeng/ksvc/master/beautify/201608/near/KSYGPUDnoiseFilter.png)|![KSYGPUBeautifyPlusFilter.png](https://raw.githubusercontent.com/fpzeng/ksvc/master/beautify/201608/near/KSYGPUBeautifyPlusFilter.png)|



|KSYBeautifyFaceFilter 50% | KSYBeautifyFaceFilter 100% |
|:---:|:---:|
|![KSYGPUBeautifyProSharpenFilter.png](https://raw.githubusercontent.com/fpzeng/ksvc/master/beautify/201608/near/KSYBeautifyFaceFilter_half.png)|![KSYGPUBeautifyProWhitenFilter.png](https://raw.githubusercontent.com/fpzeng/ksvc/master/beautify/201608/near/KSYBeautifyFaceFilter_all.png)|

| 某椒 | 某客 |
| :---: | :---:|
|![xjiao.png](https://raw.githubusercontent.com/fpzeng/ksvc/master/beautify/201608/near/huajiao.png)|![xke.png](https://raw.githubusercontent.com/fpzeng/ksvc/master/beautify/201608/near/inke.png)|