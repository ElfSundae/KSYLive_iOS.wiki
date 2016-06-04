现在水印功能只在kit类实现。

# 图片水印
目前只支持PNG格式的图片。
##使用示例
* 设置图片url
```
NSString *aPath3=[NSString stringWithFormat:@"%@/Documents/%@.png",NSHomeDirectory(),@"test"];
    UIImage *imgFromUrl3=[[UIImage alloc]initWithContentsOfFile:aPath3];
```
* 设置图片的左上角顶点信息
```
CGPoint size = CGPointMake(10, 10);
```
* 添加水印，trans是图片的透明度
```
[_kit addLogo:imgFromUrl3 pos:size trans:1.0];
```
# 时间水印

##使用示例

* 客户自定义label
```
UILabel* label = [[UILabel alloc] initWithFrame:CGRectMake(0,100, 500, 100)];
```
* 客户自定义date的格式
```
NSDateFormatter * dateFormatter = [[NSDateFormatter alloc] init];
dateFormatter.dateFormat = @"yyyy-MM-dd";
```
* 添加时间水印
```
[_kit addTimeLabel:label dateFormat:dateFormatter.dateFormat];
```  
    