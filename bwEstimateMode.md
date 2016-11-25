##带宽估计模式（网络自适应）
金山SDK提供多种网络自适应模型

> 该接口从v1.8.5后提供。

###1.网络自适应模式类型
```
typedef NS_ENUM(NSUInteger, KSYBWEstimateMode) {
    /// 默认模式 (综合模式,比较平稳)
    KSYBWEstMode_Default = 0,
    /// 流畅优先模式(消极上调, 极速下调)
    KSYBWEstMode_Negtive,
    
    /// 禁用网络自适应网络调整
    KSYBWEstMode_Disable = 1000,
};
```
###2.网络自适应模式类型
```
/**
@abstract   带宽估计模式
@discussion 带宽估计的策略选择 (开始推流前设置有效)
*/
@property (nonatomic, assign) KSYBWEstimateMode bwEstimateMode;
```
###3.使用方法
```
 _kit.streamerBase.bwEstimateMode   = KSYBWEstMode_Default;
```
