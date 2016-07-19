## 如何正确处理AVAudioSession?
### 推流音频操作
当每次点击预览时，金山KSYLive会自动做active AVAudioSession操作：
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