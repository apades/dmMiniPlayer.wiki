## 怎么隐藏画中画的标题栏？

没办法隐藏

## 为什么我的画中画标题栏背景色是红色的？

如果你在用edge，升级你的edge到126.0.2592.102及以上

## 为什么画中画是黑屏的

[chromium 131开始出现的问题](https://github.com/apades/dmMiniPlayer/issues/48)，请尝试升级插件到0.6.14版本及以上，如果还有黑屏问题请提issue

## 支持火狐和其他浏览器吗？

Firefox没有最新的画中画API，所以不打算支持。其他基于chromium的浏览器也许可以使用，但我不想测试，请使用 Edge 或 chrome。

## 在一些网站点击插件会弹出这个窗口，并且浏览器上面这行没法去掉
![image](https://github.com/user-attachments/assets/e2de0d1d-09e5-4631-a780-1f28b8097837)
![image](https://github.com/user-attachments/assets/6a8ea012-18ce-4661-b143-d6db5b7567d8)

这行没法去掉，因为他们网站用了iframe嵌套防护功能，插件就针对性的采用了[录制视频的API](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getDisplayMedia)，该API不提供隐藏功能

## 在一些网站上只能弹出没有带控制的旧画中画

这个是实在没办法才用的最保底的旧版画中画，以下已知的原因是不支持新画中画的
1. 该网站是http协议的

## 画中画的视频有些模糊，看不清文字

可以在设置里开启`[视频锐化]`功能，勉强减缓问题

## 发现一些网站因为该插件出现了显示不正常的问题

因为该插件有涉及到注入和劫持原网站的底层API，可能导致了网站不正常，可以在设置里`[禁用站点]`添加该网站url。如果不在列表里的网站出现了问题，能提供issue那更好了

目前会注入代码的网站:
1. Youtube
2. Bilibili
3. 斗鱼
4. 抖音
5. Twitch
6. ddys

## 弹幕有时很卡，连带电脑都卡

可以去试着关闭`[使用html渲染弹幕]`，或者关闭网站的弹幕功能，且最小化页面，减少系统消耗

## 画中画打开的视频有黑边

自己手动调整画中画大小到你想要的效果，或者设置`[自适应边框]`