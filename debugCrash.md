## 调试时偶现crash
### 前置条件
出现在调试阶段，上线后并不会影响用户使用。
已经出现的机型包括：
* iPhone 5s, iOS8.3
* iPad2
如果其他机型，欢迎补充。


### 避免方法
在调试阶段，如果在以上机型上出现crash，需要修改target。

**xcode中，target->Edit Scheme->Run->Options->GPU Frame Capture，设置为Disabled。**

如下图所示:

![ScreenShot](images/debugCrash.png)
