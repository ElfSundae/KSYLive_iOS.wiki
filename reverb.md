#场景
当主播想要不同的声音特效时。
#方法
类型   
```
int  _iReverb＝ 0;//录音棚
     _iReverb++;//KTV
     _iReverb++;//小舞台
     _iReverb++;//演唱会
```
开启
```
_audioReverb = [[ KSYAudioReverb alloc] initWithType:_iReverb];
```
结束
```
_audioReverb ＝ nil;
```
