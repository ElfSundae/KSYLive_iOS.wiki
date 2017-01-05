### 常见问题
** 0. 常见的问题,推荐到github的issue中搜索答案 **
   * [进行中的问题](https://github.com/ksvc/KSYLive_iOS/issues?q=is%3Aopen+is%3Aissue)
   * [已解决的问题](https://github.com/ksvc/KSYLive_iOS/issues?q=is%3Aissue+is%3Aclosed) 

**1. SDK是否需要鉴权？**
<pre>
不需要鉴权。
</pre>
**2. 集成方式？**
<pre>
我们的SDK中提供了两种集成方式
1.封装类：KSYGPUStreamerKit ＝ KSYGPUCamera + KSYBgmPlayer + KSYAudioMixer+...
2.积木类：KSYGPUStreamer（用户可以通过自己的需要来添加想要的功能）
</pre>
**3. 用户可以自定滤镜吗？**
<pre>
可以
</pre>
**4. 在推流开始以后可以修改分辨率吗？**
<pre>
不可以，分辨率在预览之前就已经设置完成，在推流开始就不能修改。
</pre>
**5. SDK是否可以在断开连接后，自动重新连接？**
<pre>
可以，SDK会监测当前推流的状态，当监测到connection break后,会自动重新连接。
</pre>
**6. 我们sdk大小几十兆为什么集成到APP后增量只有几兆？**
<pre>
正常的程序有编译、链接两个阶段， 静态库是编译后的内容 , 是比较大的，它把所有可能被用到的内容都
包含进去了，还有模拟器的内容 ，最后生成APP的时候，还有一个链接的环节, 把真正用的内容放到app里去
时，模拟器之类的内容都被去掉了，所以集成到APP的增量只有几兆。
</pre>

**7. 为什么我推流过程中，iPhone会自动锁屏？**
<pre>
请在开始预览前配置idleTimerDisabled为YES，在推出推流后设置为NO：
[UIApplication sharedApplication].idleTimerDisabled=YES;
</pre>