#场景
主播可以在预览时打开美颜截图，作为自己的房间的图片
## 截图保存文件
takePhotoWithQuality参数配置：
jpegCompressionQuality:设置图像的压缩比例
filename:图片的文件名
```
-(void) takePhotoWithQuality:(CGFloat)jpegCompressionQuality
                     fileName:(NSString *)filename;
[_kit.streamerBase takePhotoWithQuality:1 fileName:@"3/4/c.jpg"];
```
## 截图提供UIImage
getSnapshotWithCompletion获取当前编码/预览的截图，通过完成代码块获取到截图完成的图像
```
- (void)saveImage: (UIImage *)image
               to: (NSString*)path {
    NSString * dir = [NSHomeDirectory() stringByAppendingString:@"/Documents/"];
    NSString * file = [dir stringByAppendingPathComponent:path];
    NSData *imageData = UIImagePNGRepresentation(image);
    BOOL ret = [imageData writeToFile:file atomically:YES];
    NSLog(@"write %@ %@", file, ret ? @"OK":@"failed");
}
[_kit.streamerBase getSnapshotWithCompletion:^(UIImage * img){
   [weakself saveImage: img
                    to: @"snap1.png" ];
}];
```
