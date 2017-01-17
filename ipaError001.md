## 问题: 打包ipa时, 出现如下错误 (SDK version: <= 1.9.4.1)
"Unexpected CFbundleExecutableKey. ... KSYGPUResource.bundle does not contain a bundle executable."

![Unexpected CFbundleExecutableKey](wiki/images/ErrCFbundleExecutableKey.png)

## 解决方法1
请在打包前, 打开KSYGPUResource.bundle的 Info.plist 文件, 将Executable file 所在行删除即可.

![Executable file row](wiki/images/execFileRow.png)

## 解决方法2
升级到1.9.5 (coming soon)