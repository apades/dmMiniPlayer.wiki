## 怎么隐藏画中画的标题栏？

没办法隐藏

## 为什么我的画中画标题栏背景色是红色的？

如果你在用edge，升级你的edge到126.0.2592.102及以上

## 为什么画中画是黑屏的

请尝试升级到0.6.14版本及以上，如果还有黑屏问题请提issue

## 支持火狐和其他浏览器吗？

Firefox没有最新的画中画API，所以不打算支持。其他基于chromium的浏览器也许可以使用，但我不想测试，请使用 Edge 或 chrome。

## 在一些网站点击插件会弹出这个窗口，并且浏览器上面这行没法去掉
![image](https://github.com/user-attachments/assets/e2de0d1d-09e5-4631-a780-1f28b8097837)
![image](https://github.com/user-attachments/assets/6a8ea012-18ce-4661-b143-d6db5b7567d8)

这行没法去掉，因为采用了[录制视频的API](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getDisplayMedia)，他不提供隐藏功能

## 在一些网站上只能弹出没有带控制的旧画中画

那些网站启动了一些保护措施，所以没法用