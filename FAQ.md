### 常见问题
**1. SDK是否需要鉴权？**
<pre>
不需要鉴权。
</pre>
**2. 集成方式？**
<pre>
我们的SDK中提供了两种集成方式
1.封装类：KSYGPUStreamerKit ＝ KSYGPUCamera + KSYBgmPlayer + KSYAudioMixer+...
2.积木类：KSYKSYGPUStreamer（用户可以通过自己的需要来添加想要的功能）
</pre>
**3. 用户可以自定滤镜吗？**
<pre>
可以
</pre>
**4. 在推流开始以后可以修改分辨率吗？**
<pre>
不可以，分辨率在预览之前就已经设置完成，在推流开始就不能在修改。
</pre>
**5. SDK是否可以在断开链接后，自动重新连接？**
<pre>
可以，SDK会监测当前推流的状态，当监测到connection break,后会自动重新连接。
</pre>