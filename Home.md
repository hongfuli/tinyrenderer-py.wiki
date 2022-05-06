# 这个项目是什么？
某天，在 B 站看了一个很不错的视频：[GAMES101 现代计算机图形学入门](https://www.bilibili.com/video/BV1X7411F744/)，恰巧又在评论区看到了一个留言，推荐了这个入门课程：[tinyrenderer](https://github.com/ssloy/tinyrenderer)，用 500 行代码一步步实现一个简单的光栅（rasterizer）图形引擎，因为我所推崇的学习方式就是多动手，比如某个项目是用 A 语言写的，我自己就用 B 或者 C 语言完全重写一遍，当你1比1写完后，基本上所以细节都知道个七七八八了。So, 我用 Python 把这个项目（C++写的）重写了一遍。

为了讲解计算机图形学最基础入门知识，原项目作者没有引入任何图形相关的外部依赖，所以作为 Python 版翻译，当然也不会引入任何外部图形 SDK。项目中生成的图片使用的 [TGA](https://en.wikipedia.org/wiki/Truevision_TGA) 格式，数据格式比较简单，这里使用的这个库：[pyTGA](https://github.com/MircoT/pyTGA)，有兴趣可以看 tga.py 代码。