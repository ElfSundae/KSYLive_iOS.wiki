### 后台推流
#### 简介
开启后,再SDK切到后台时会触发推纯音频流,观看端可获得连续的拉流体验;
#### 约束
该功能在v1.7.2(含)支持。
#### 配置
在工程的 Capability 中开启Backgroud Modes,并勾选Audio,AirPlay,and Picture in Picture.

![setAudio](images/setBackgrounAudio.png)

#### 关闭后台推流
当我们开启了后台推流权限，但是我们又不想在后台采集、推流是我们改如何做呢？

1.监听进入后台事件
```
[[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(enterBg:) name:UIApplicationDidEnterBackgroundNotification object:nil];
- (void)enterBg:(NSNotification *)not{  //app will resigned
    // 进入后台时, 将预览从图像混合器中脱离, 避免后台OpenGL渲染崩溃
    [_kit.vPreviewMixer removeAllTargets];
    [_kit.vStreamMixer removeAllTargets];
    [_kit.aCapDev stopCapture];
}
```
2.监听进入前台事件
```
[[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(becameActive:) name:UIApplicationDidEnterBackgroundNotification object:nil];
- (void)becameActive:(NSNotification *)not{  //app will resigned
    // 回到前台, 重新连接预览
    [_kit setupFilter:self.ksyFilterView.curFilter];
    [_kit.aCapDev startCapture];
}
```
