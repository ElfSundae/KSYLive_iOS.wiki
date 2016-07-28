## 如何正确处理AVAudioSession?
### 推流音频操作
当每次点击预览时，金山KSYLive会设置AVAudioSession category：
<pre>
[[AVAudioSession sharedInstance] setCategory:AVAudioSessionCategoryPlayAndRecord
                                 error:nil];
</pre>
在整个采集推流过程中，KSYLive并不会调用以下接口进行active或者deactive操作。
<pre>
[[AVAudioSession sharedInstance] setActive:YES error:nil]；
</pre>
> 当调用pip画中画功能时，将进入ksyplayer音频操作逻辑。

### 音频输出
当在推流时，使用AVAudioPlayer播放音频，此时声音默认从听筒中输出。如果希望从扬声器中输出，需要对AVAudioSession做如下操作：
<pre>
    AVAudioSession *session = [AVAudioSession sharedInstance];
    AVAudioSessionCategoryOptions opts = [session categoryOptions];
    opts |= AVAudioSessionCategoryOptionDefaultToSpeaker;
    [session setCategory:session.category
             withOptions:opts
                   error:nil];
</pre>
或者设置
<pre>
_kit.bDefaultToSpeaker = YES;
_kit. bAllowBluetooth = YES;
</pre>

### 第三方音乐播放APP
> 使用第三方音乐时，会发现声音从听筒发出。
 
当启动推流APP后，需要在推流初始化时，bInterruptOtherAudio需要置为NO，同时监听UIApplicationDidBecomeActiveNotification通知。

当前APP切后台启动其他音乐播放APP播放音乐后，切回推流APP需要异步overrideOutputAudioPort为外置音乐播放器，才能保证第三方APP音乐声音从speaker输出，不然会从听筒输出。

<pre>
_kit.bInterruptOtherAudio = NO;
[[NSNotificationCenter defaultCenter] addObserver:self
                                         selector:@selector(becameActive)
                                             name:UIApplicationDidBecomeActiveNotification
                                           object:nil];
- (void)enableAudioToSpeaker{
    dispatch_after(dispatch_time(DISPATCH_TIME_NOW, (int64_t)(0.5 * NSEC_PER_SEC)), dispatch_get_main_queue(), ^{
        [[AVAudioSession sharedInstance] overrideOutputAudioPort:AVAudioSessionPortOverrideSpeaker error:nil];
    });
}
- (void)becameActive{
    [self enableAudioToSpeaker];
}

</pre>
或者设置
<pre>
_kit.bDefaultToSpeaker = YES;
_kit. bAllowBluetooth = YES;
</pre>
