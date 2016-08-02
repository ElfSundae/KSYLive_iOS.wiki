# 积木类使用说明
用户可以自己采集音视频数据，使用金山云SDK推流模块，完成推流功能时，可以进行如下配置。

## 用户采集数据
原始数据：使用AVFoundation框架，提供的基本类AVCaptureDeviceInput，AVCaptureSession，AVCaptureVideoDataOutput，AVCaptureAudioDataOutput完成时音频的采集和输出，通过AVCaptureVideoDataOutputSampleBufferDelegate,AVCaptureAudioDataOutputSampleBufferDelegate代理
```
-(void) captureOutput:(AVCaptureOutput *)captureOutput didOutputSampleBuffer:(CMSampleBufferRef)sampleBuffer fromConnection:(AVCaptureConnection *)connection {}来完成音视频数据输出;
```
当用户输出的音频数据为NSDATA类型时，需要用户自己转换数据类型：
* 获得音频格式
```
-(AudioStreamBasicDescription) getAudioFormat{
    AudioStreamBasicDescription format;
    format.mSampleRate = 44100;
    format.mFormatID = kAudioFormatLinearPCM;
    format.mFormatFlags = kAudioFormatFlagIsSignedInteger | kAudioFormatFlagIsPacked;
    format.mBytesPerPacket = 2;
    format.mFramesPerPacket = 1;
    format.mBytesPerFrame = 2;
    format.mChannelsPerFrame = 1;//目前只支持单声道
    format.mBitsPerChannel = 16;
    format.mReserved = 0;
    return format;
}
```
* 获得音频格式
```
- (CMSampleBufferRef)createAudioBuffer:(NSData *)sample_data
                           sampleCount:(size_t)sample_position_
                          channelCount:(size_t)nchans
{
    OSStatus status;
    CMBlockBufferRef bbuf = NULL;
    CMSampleBufferRef sbuf = NULL;
    short *samples = (short *)sample_data.bytes;
    
    size_t buflen = sample_data.length;
    status = CMBlockBufferCreateWithMemoryBlock(kCFAllocatorDefault, samples, buflen, kCFAllocatorNull, NULL, 0, buflen,
                                                0, &bbuf);
    
    if (status != noErr)
    {
        NSLog(@"CMBlockBufferCreateWithMemoryBlock error");
        return NULL;
    }
    CMTime timestamp = [self getCurrentCMTime];
    status = CMAudioSampleBufferCreateWithPacketDescriptions(kCFAllocatorDefault, bbuf, TRUE, 0, NULL, _audio_fmt_desc_,
                                                             sample_data.length / nchans / sizeof(short), timestamp,
                                                             NULL, &sbuf);
    if (status != noErr)
    {
        NSLog(@"CMSampleBufferCreate error");
        return NULL;
    }
    CMTimeShow(timestamp);
    NSLog(@"aaaaaa");
    CFRelease(bbuf);
    _audioFrames = _audioFrames + buflen/nchans/sizeof(short);
    return sbuf;
}
```
## 推流模块
推流模块基本配置：
* 构造推流实例
```
_gpuStreamer = [[KSYGPUStreamer alloc] initWithDefaultCfg];
```
* 日志回调
```
    _gpuStreamer.streamerBase.logBlock = ^(NSString *string){
        NSLog(@"logBlock: %@", string);
};
```
* 参数配置
```
    _gpuStreamer.streamerBase.videoCodec = KSYVideoCodec_X264;//编码方式
    _gpuStreamer.streamerBase.videoFPS   = frameRate;//视频帧率
    _gpuStreamer.streamerBase.audiokBPS  = 48;   // 音频码率
    _gpuStreamer.streamerBase.enAutoApplyEstimateBW = YES／NO;//是否开启码率自适应
    _gpuStreamer.streamerBase.videoInitBitrate  = 600; // k bit ps//初始码率
    _gpuStreamer.streamerBase.videoMaxBitrate   = 1000; // k bit ps//最大码率
    _gpuStreamer.streamerBase.videoMinBitrate   = 0;  // k bit ps//最小码率
```
* 开始推流
```
    [_gpuStreamer.streamerBase startStream: _hostURL];//_hostURL为推流地址
    [_gpuStreamer.streamerBase stopStream];
```
* 结束推流
```
    [_gpuStreamer.streamerBase stopStream];
```