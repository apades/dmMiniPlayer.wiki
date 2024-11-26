# docPIP的播放实现方式

## 转移网页视频标签到画中画
![image](https://github.com/user-attachments/assets/bae91750-3f7c-4597-a2e1-c3496ca1d114)

直接将原网页的`<video />`标签转移到画中画中

- 优点
  1. 性能最好
  2. 交互延迟感最低
  3. 支持同源iframe里src为http的视频
- 缺点
  1. 不支持同源iframe里的src为blob开头的视频
  2. 不支持非同源iframe里的视频

## 双视频模式
![image](https://github.com/user-attachments/assets/32c06147-ab05-47fc-8314-dee65ed8aef8)

通过canvas的`ctx.drawImage(videoEl)` + `requestAnimationFrame`，最后从canvas中`captureStream()`获取流，放到画中画的`<video />`标签中播放

**该模式也是旧画中画模式的实现方式**

- 优点
  1. 支持同源iframe里的src为blob开头的视频
  2. 播放的视频帧率能达到源视频帧率
- 缺点
  1. 非常消耗系统资源
  2. 不支持无CORS的第三方视频
  3. 不支持非同源iframe里的视频

## 不经过canvas的双视频模式
![image](https://github.com/user-attachments/assets/9d506dba-e111-46f2-8d33-3f620e559f60)

通过源视频的`captureStream()`获取流，放到画中画的`<video />`标签中播放。与上面的`双视频模式`类似，只少了用canvas绘制的流程

- 优点
  1. 支持同源iframe里的src为blob开头的视频
  2. 相比`双视频模式`，资源消耗少了点
- 缺点
  1. 经测试60帧源视频没法还原其播放帧率
  2. 不支持无CORS的第三方视频
  3. 不支持非同源iframe里的视频

## 网页录制功能
![image](https://github.com/user-attachments/assets/a52d7bb3-6918-4a0b-a276-aaea4cd6defa)

使用[`navigator.mediaDevices.getDisplayMedia`](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getDisplayMedia)录制网页，然后通过[`cropTarget`](https://developer.chrome.com/docs/web-platform/region-capture#deriving_a_croptarget)裁剪范围，再把该视频流放到画中画的`<video />`标签中播放

- 优点
  1. **支持非同源iframe里的视频**
  2. 唯一可以绕过[`EME`](https://web.dev/articles/media-eme)限制
  3. 支持无CORS的第三方视频
- 缺点
  1. 无法隐藏浏览器顶部的共享标签页提示 ![image](https://github.com/user-attachments/assets/6a8ea012-18ce-4661-b143-d6db5b7567d8)
  2. 视频交互有略微延迟
  3. 需要chrome 104版本及以上
  4. 该网页的其他操作导致视频不在视窗内，会导致画中画的视频不正常
  5. 源视频中的播放器上功能、浮动元素会被录制进去

## ⚠ 网页录制功能增强版
该模式需要`chrome://flags/#element-capture`开启，与[网页录制功能](#网页录制功能)差不多，但[`cropTarget`](https://developer.chrome.com/docs/web-platform/region-capture#deriving_a_croptarget)替换成[`restrictionTarget`](https://screen-share.github.io/element-capture/)

> [!NOTE]
> 该模式已经开发完但没有放出来

- 优点
   1. 相比[网页录制功能](#网页录制功能)，源视频中的播放器上功能、浮动元素不会被录制进去
- 缺点
   1. 测试下来网页会非常卡，性能很差
   2. 无法录制非同源iframe的视频，而cropTarget却可以

## ⚠ 插件录制功能
使用插件的[`tabCapture`](https://developer.chrome.com/docs/extensions/reference/api/tabCapture)录制，然后网页获取到`mediaStream`放到`canvas`上进行裁剪，与[网页录制功能](#网页录制功能)相似

> [!NOTE]
> 该模式已经开发完但没有放出来

- 优点
   1. 相比[网页录制功能](#网页录制功能)，没有浏览器顶部的共享标签页提示
- 缺点
   1. 测试下来浏览器会非常卡，Intel集显730 + 12400最多只能跑30帧视频，60帧会导致浏览器卡顿崩溃
   2. 和[网页录制功能](#网页录制功能)一样，也不能滚动网页

## webRTC
![image](https://github.com/user-attachments/assets/4ed7c9cd-15be-4c0b-8a34-1c8617ed7b0a)

先用`captureStream`从源视频中获取流，然后通过`webRTC`发送到top窗口，top窗口中再把该视频流放到画中画的`<video />`标签中播放

- 优点
  1. **支持非同源iframe里的视频**
  2. 相比`网页录制功能`，没有了顶部的共享标签页提示
- 缺点
  1. 视频交互有略微延迟
  2. 不支持无CORS的第三方视频，但会先尝试添加cross origin，如果还是不支持就没办法了
  3. 刚启动时视频可能有模糊问题

## 劫持视频数据
![image](https://github.com/user-attachments/assets/9944c650-1e18-4c55-ab2f-0fd842b435b6)

> [!NOTE]
> 正在进行中

通过注入代码改写`MediaSource`，从源头拿到`sourceBuffer`到画中画的自定义`MediaSource` + `<video />`播放
- 优点
  1. 支持非同源iframe里的视频
  2. 不经过任何二次处理的原始视频
- 缺点
  1. 只能支持src为blob开头的视频
  2. 可能会占用更多内存，并且作为2个单独播放器，还会消耗更多系统资源