---
title: GNOME扩展配置重置
date: 2026-12-6
tags:
  - 年份-2026
  - 阶段-自由
  - 文体-配置教程
  - 篇幅-中长篇
  - 主题-GNOME
  - 主题-dconf
  - 主题-Linux
---

一些GNOME扩展包含了大量可自定义配置，用[Extension Manager](https://flathub.org/en/apps/com.mattjakeman.ExtensionManager)可以管理扩展及其配置。有的时候扩展配置调错了，扩展内又没有自带配置重置功能，删除重装扩展还不一定能清理掉。

问了一下DeepSeek，说是用 `dconf` 这个命令可以列出、修改和重置GNOME应用的配置。比如我安装了【Dash to Panel (@charlesg99)】，其配置项相当的多，有不少【字体大小】、【图标大小】、【图标间距】这类配置按钮使用滑动条样式而不是可输入数字的加减框。不小心手一抖拉太长了或拉短了，不记得默认值是多少的时候就非常头痛。

列出所有配置，使用 `dconf list /path/to/app`，不知道路径没关系，多按几下TAB键，来回修改路径多看看就有了。然后使用 `dconf reset -f /path/to/app` 可以重置这个GNOME应用或扩展的配置。

拿上面的【Dash to Panel】举例，使用 `dconf reset -f /org/gnome/shell/extensions/dash-to-panel/` 就能重置配置了。

上述操作有个APP叫[Dconf Editor](https://flathub.org/en/apps/ca.desrt.dconf-editor)可以找到路径对应的列表，找到 `/org/gnome/shell/extensions/dash-to-panel/`，对 `/dash-to-panel/`点击右键，选择【Reset recursively】，再点击底部【Apply】就重置了，跟命令行操作的作用相同。

`dconf` 这个东西，在Windows上应该对应【注册表】。如果只是单纯的配置文件，保存在一个特定目录，比如 `~/.config` 中。`dconf` 这种应该是一个专门的数据库用来存放所有桌面应用的配置数据，避免大量配置文件乱放、配置文件格式不统一导致维护困难。

另外我再说一嘴【Dash to Panel】配置界面这样的滑动条设计没有考虑过用户的使用体验，表面看上去美观，用户用起来却非常不便。像是【字体大小】这种配置，范围从 0-96 都是可配置的，但实际上，用户基本只使用前 50% 的数值，滑动条又短，拖动加一或减一简直就是种折磨。
