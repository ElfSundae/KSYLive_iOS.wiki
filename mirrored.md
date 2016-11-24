#预览和推流分别镜像
##场景
镜像分为2种，预览镜像和推流端镜像，在kit类里面可以设置，可以实现动态的配置。
* 预览镜像SDK接口
```
/**
 @abstract 预览设置成镜像模式，默认为NO
*/
@property (nonatomic, assign) BOOL previewMirrored;
```
* 推流镜像SDK接口
```
/**
  @abstract 推流设置成镜像模式,默认为NO
*/
@property (nonatomic, assign) BOOL streamerMirrored;

```

##使用示例

* 打开预览镜像
```
_kit.previewMirrored = YES;
```
* 打开推流镜像
```
_kit.streamerMirrored = YES;
```
#注意事项

previewMirrored的设置一定要在预览界面生成以后才能设置，否则不会生效。
