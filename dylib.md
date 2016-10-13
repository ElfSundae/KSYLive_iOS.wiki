## 如何使用动态库?
### 1. 编译动态库
当前库中未包含动态库，需要自行编译输出
* clone KSYLive_iOS.git
* 进入releaseFramework目录
* 执行release-libKSYLive.sh脚本
* framework目录下查找libksygpuliveDy.framework

示例调用脚本如下
```
git clone https://github.com/ksvc/KSYLive_iOS.git KSYLive_iOS --depth 1
cd KSYLive_iOS/releaseFramework
./release-libKSYLive.sh libksygpulive lite dy
ls ../framework
```
将出现libksygpuliveDy.framework

### 2. 动态库配置
使用动态库时，配置如下图所示
![dylib_config.png](https://github.com/ksvc/KSYLive_iOS/wiki/images/dylib_config.png)
如果未进行以上配置，运行时将会出现如下错误
```
dyld: Library not loaded: @rpath/...
  Referenced from: ...
  Reason: image not found
```

### 3. framework说明
直播SDK位于framework目录下，ipa size是支持bitcode时的demo size，包含GPUImage和Bugly等第三方库。

|名称|库名称|库size| ipa size|  iOS要求|
| :---: | :---:|:---:|:---:|:---:|
|直播SDK静态库| libksygpulive.framework|105M|5.7M| 7.0及以上|
|直播SDK动态库| libksygpuliveDy.framework|74M|6.9M| 8.0及以上|

> 为什么framework这么大？

> 因为framework包括了armv7/arm64/i386/x86_64 四个体系结构。

> 同时libksygpuliveDy还将GPUImage包含进去了。

### 优缺点
* 静态库体积更小，直播SDK对ipa的影响只有5.7M（含GPUImage和Bugly）
* 静态库iOS版本要求更低，只需要iOS 7.0。
* 动态库能解决ffmpeg冲突问题。
* 静态库对第三方库有更多的依赖库。静态库依赖以下第三方库：
  * GPUImage.framework
  * libstdc++.6.tbd

### 动态库提交app store
为了能够顺利提交app至app store, 需要移除动态库中的x86_64和i386平台，具体操作如下:

进入libksygpuliveDy.framework目录，执行命令：
* lipo libksygpuliveDy -remove x86_64  -output libksygpuliveDy
* lipo libksygpuliveDy -remove i386  -output libksygpuliveDy

执行完成后可使用lipo -info libksygpuliveDy 命令确认当前的动态库已经移除上面两个平台。

如果不执行上述操作，那么在提交app store的时候，可能会出现ITMS-90087, ITMS-90209, ITMS-90125错误。