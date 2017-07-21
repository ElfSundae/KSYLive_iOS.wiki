## 静态贴纸推流

### 1. 使用场景
在直播过程中，主播可以使用贴纸功能，将选中的静态贴纸与摄像头画面合成后，一起推送给观众端，该功能从v2.5.1版本引入

### 2. 使用示例
* 先构造kit类的实例
```
KSYGPUStreamerKit *kit = [[KSYGPUStreamerKit alloc] initWithDefaultCfg];
```
#### 2.1 构建贴纸图层及对贴纸操作
```
//贴纸页面(贴纸列表view在贴纸页面创建的时候就会添加到这个图层上)
_colView = [[KSYCollectionView alloc] init];
_colView.frame = self.view.frame;
//贴纸组合view
_decalBGView = [[KSYDecalBGView alloc] init];
_decalBGView.frame = self.view.frame;
[_colView addSubview:_decalBGView];
//单个贴纸view
_decalView = [[KSYDecalView alloc] initWithImage:image];
[_decalBGView addSubview: _decalView];
```
用户在贴纸界面选定贴纸后，可通过回调函数对贴纸进行旋转、缩放和删除操作
```
@property (nonatomic, copy)void(^DEBlock)(NSString *imgName);
```
#### 2.2 添加推流贴纸图层
```
_kit.aePic = [[GPUImageUIElement alloc] initWithView:_decalBGView];
[_kit.vStreamMixer  clearPicOfLayer:_aeLayer];
[_kit.aePic removeAllTargets];
[_kit.aePic addTarget:_kit.vStreamMixer atTextureLocation:_aeLayer];
```
每次贴纸操作完成后，推流贴纸图层刷新一次

#### 2.3 启动采集
```
[_kit startPreview:self.view];
```
#### 2.4 启动推流
```
NSString *rtmpSrv  = @"rtmp://test.uplive.ksyun.com/live/888";
NSURL* _hostURL = [[NSURL alloc] initWithString:rtmpSrv];
[_kit.streamerBase startStream:_hostURL];
 ```
#### 2.5 停止推流
```
[_kit.streamerBase stopStream];
```
#### 2.6 停止采集
```
[_kit stopPreview];
```
### 3. 说明
静态贴纸在demo中不支持UI旋转
