## 

### 问题一: 打包ipa时, 出现如下错误 (SDK version: <= 1.9.4.1)
"Unexpected CFbundleExecutableKey. ... KSYGPUResource.bundle does not contain a bundle executable."

![UnexpectedCFbundleExecutableKey](images/ErrCFbundleExecutableKey.png)

> 解决方法1: 请在打包前, 打开KSYGPUResource.bundle的 Info.plist 文件, 将Executable file 所在行删除即可.

![ExecutableFileRow](images/execFileRow.png)

> 解决方法2: 升级到v1.9.5及以上版本


### 问题二: 苹果审核时检查到APP中存在CallKit而被拒掉

> 说明: 从v1.9.4版本开始，因SDK中的部分功能需要而引入了CallKit，苹果可能会认为提审的APP与CallKit没有业务关系而拒绝  

> 解决方案: 请在提审信息中带上相关说明，阐明必要性即可。

> 例如：直播时收到来电会使用CallKit进行电话开始、结束状态监听，存在强业务相关性。