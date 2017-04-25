# 图像到GPU的输入输出

为了支持图像的采集和处理, 我们往往会需要在内存和GPU之间传输图像

本SDK提供了 KSYGPUPicInput和KSYGPUOutput两个类来实现这个传输的过程.

直播过程中我们用到图像的像素格式主要有3种

| 像素格式 | iOS OSType |
|  -----  | ---  |
| NV12 | kCVPixelFormatType_420YpCbCr8BiPlanarVideoRange | 
| I420 | kCVPixelFormatType_420YpCbCr8Planar |
| BGRA | kCVPixelFormatType_32BGRA |

KSYGPUPicInput 和  KSYGPUOutput 能够支持以上3种格式的输入和输出.

下面列举一些可能的传输情况:  KSYGPUPicInput 和  KSYGPUOutput 下文简称 picIn, picOut.

1. 最基本的纯GPU处理的情况:  摄像头采集得到 NV12 的图像, 直接通过 picIn 输入到GPU, 经过美颜后送入预览,并通过 picOut 送入streamer 编码推流.    
![basic flow](http://g.gravizo.com/source/svg/basic_flow?https%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2Fksvc%2FKSYLive_iOS%2FGPUPicture_IO.md)     
<!---     
basic_flow
digraph G {
    rankdir = LR;
    node [shape="box"];
    KSYAVFCapture;picIn;picOut;preview;streamer;
    node [shape="Mrecord"];
    GPUFilters;
    KSYAVFCapture -> picIn[label="NV12"];
    picIn -> GPUFilters;
    GPUFilters ->  picOut;
    picOut -> streamer[label="BGRA/\nNV12/I420"];
    GPUFilters -> preview;
  }
basic_flow
-->        
其中, 到streamer选择 NV12 的效率高一些

2. 采集后先用CPU的滤镜或贴纸处理, 处理后通过 picIn 输入到GPU, 经过美颜后送入预览,并通过 picOut 送入streamer 编码推流.    
![preprocess flow](http://g.gravizo.com/source/svg/preprocess?https%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2Fksvc%2FKSYLive_iOS%2FGPUPicture_IO.md)     
<!---
preprocess
digraph G {
    rankdir = LR;
    node [shape="box"];
    KSYAVFCapture;picIn;picOut;preview;streamer;
    node [shape="Mrecord"];
    GPUFilters;
    CPUFilters[label="CPU滤镜\n或贴纸"];
    KSYAVFCapture -> CPUFilters[label="BGRA"];
    CPUFilters->picIn[label="BGRA"];
    picIn -> GPUFilters;
    GPUFilters ->  picOut;
    picOut -> streamer[label="BGRA/\nNV12/I420"];
    GPUFilters -> preview;
  }
preprocess
-->     
一般CPU上的滤镜和贴纸比较常用的是BGRA.

3. 采集图像通过 picIn 输入到GPU, 经过美颜处理后通过 picOut导出, 送入CPU的贴纸等效果,结果通过 picIn送回GPU预览, 同时送入streamer 编码推流.    
![middle process flow](http://g.gravizo.com/source/svg/middleproc?https%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2Fksvc%2FKSYLive_iOS%2FGPUPicture_IO.md)
<!---
middleproc
digraph G {
    rankdir = LR;
    node [shape="box"];
    KSYAVFCapture;picIn;picOut;preview;streamer;
    picBack;
    node [shape="Mrecord"];
    GPUFilters;
    CPUFilters[label="CPU滤镜\n或贴纸"];
    KSYAVFCapture ->picIn[label="NV12"];
    picIn -> GPUFilters;
    GPUFilters ->  picOut;
    picOut -> CPUFilters[label="BGRA"];
    CPUFilters->streamer[label="BGRA"];
    CPUFilters->picBack[label="BGRA"];
    picBack -> preview;
  }
middleproc
-->