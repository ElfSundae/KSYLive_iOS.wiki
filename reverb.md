#场景
当主播想要不同的声音特效时。
#方法
类型   
```
int  _iReverb＝ 0;//录音棚
     _iReverb ＝1;//KTV
     _iReverb ＝2 ;//小舞台
     _iReverb ＝3 ;//演唱会
```
开启
```
_audioReverb = [[ KSYAudioReverb alloc] initWithType:_iReverb];
```
结束
```
_audioReverb ＝ nil;
```
