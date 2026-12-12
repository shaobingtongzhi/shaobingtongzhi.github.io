---
title: Mac 停在大版本不升级：软件更新红点的彻底解决
date: 2026-12-12
tags:
  - macOS
  - 软件更新
  - Pin-MacOS
  - Dock
  - 红点
categories:
  - 杂文
  - 问题处理
---

# 问题现象

系统偏好设置的 Dock 图标上挂着一个红色的 `1`，点开是「macOS Sequoia 15.8.3 可用」，7.87 GB。点「以后提醒我」，过几天它又回来。

这台机器是 2018 款 13 寸 MacBook Pro（i7-8559U / 16 GB / Iris Plus 655），停在 macOS Monterey 12.7.6。红点本身不碍事，但它每天都在提醒你一件你不想处理的事——这才是真正烦人的地方。

# 先做一道选择题：升还是不升

在折腾红点之前，先把根本问题想清楚：**这台机器到底该不该升到 15？**

| 维度 | macOS 12.7.6 (Monterey) | macOS 15.8.3 (Sequoia) |
| --- | --- | --- |
| 发布 / 性质 | 2024 年 7 月，Monterey 最终版 | 2026 年 11 月，Sequoia 维护版 |
| 支持状态 | 已终止支持（2024 年 9 月起） | 仍在收安全补丁 |
| 硬件门槛 | 低，2015 年后多数机型可跑 | 较高，Intel 需 2018 年后 + 全系 Apple Silicon |
| 性能 | 老机器上的成熟状态 | 2018 Intel 机型实测有掉帧、风扇变勤、续航约 10% 下降 |
| 新功能 | 无 | Apple Intelligence 等——但 2018 Intel 用不上 |
| 升级成本 | — | 跨 3 个大版本，开发环境要重装半天 |

关键点有两个：

1. **这台机器的系统天花板就是 15**。13 寸 MacBook Pro 从 2018 款起才进 Sequoia 支持名单，而 macOS 26 Tahoe / 27 直接把 2018 款拒之门外。也就是说，15 是它能跑的最后一代。
2. **升级的唯一实质收益是安全补丁**，新功能它一样都用不上。而代价是实打实的性能下降和环境重建。

所以对这台机器而言，不升是合理选择：**升完不一定比现在好用**。既然决定留住 12.7.6，接下来就只剩一件事——把那个红点干掉。

# 红点为什么那么难缠

先搞清楚它从哪来，不然会走很多弯路。

那个红色角标**不是通知中心画的**，而是 macOS 检测到有可用更新后，由软件更新模块直接打在 Dock 图标上的系统级角标。这带来两个后果：

- 在「系统偏好设置 → 通知」里**找不到「软件更新」这一项**，自然也就没有「标记应用程序图标」的开关可关；
- 你每打开一次软件更新面板，系统就重新检查一次更新，红点随之重新打上——**关掉再开，它还在**。

理解了这点，下面这些失败尝试就都说得通了。

# 几个不管用的办法

| 方法 | 结果 |
| --- | --- |
| 通知设置里关「软件更新」角标 | Monterey 的通知列表里压根没有这一项，无从下手 |
| 软件更新 → 高级 → 关掉自动检查 | 能管住未来，但**已经挂着的红点不会消**；再点开面板照样回来 |
| 把图标从 Dock 拖走 | 有效，眼不见心不烦；但要开设置时得走聚焦搜索，略麻烦 |
| 装完 15.8.3 | 红点肯定消，但代价上面说过了 |

顺带一提，那个 `defaults write com.apple.systempreferences AttentionPrefBundleIDs 0 && killall Dock` 命令（见旧文[如何关闭 Mac 更新小红点](./如何关闭-Mac-更新小红点.md)）能用，但它是**一次性擦除**：只要再打开一次软件更新面板，红点就又回来了。对"每天都想打开设置看一眼"的人不适用。

# 根治方案：Pin-MacOS

[Pin-MacOS](https://github.com/hulatu/Pin-MacOS) 是一个可完全还原的纯 shell 脚本，思路跟上面那些"擦角标"的方法完全不同——**它从源头让系统发现不了更新**：

- 关闭系统原生更新提示（红点、弹窗、Safari 更新提醒一并消失）；
- 在 `/etc/hosts` 里追加带标记的屏蔽段，拦住苹果更新服务器；
- 禁用相关 launchd 通知任务；
- 原配置全部备份，随时可一键还原。

装完之后，打开软件更新面板看到的是「您的 Mac 运行的已是最新版本 — macOS Monterey 12.7.6」——世界清净。

## 安装

```sh
git clone https://github.com/hulatu/Pin-MacOS.git ~/Pin-MacOS
cd ~/Pin-MacOS
chmod +x pin-macos.sh
sudo ./pin-macos.sh install
```

最后一步需要管理员密码。安装是幂等的，重复执行不会把备份覆盖成「已修改」的版本。

## 验证

```sh
./pin-macos.sh status          # 看安装状态，不需要 root
sudo ./pin-macos.sh verify     # 实际扫一次，确认拿不到更新
```

`verify` 会真的调一次 `softwareupdate --list`，等待十几秒到一分钟。它有两种"成功"：扫不到任何更新，或者扫描直接失败、服务器不可达——后者其实更彻底。

装完红点应当场消失；没消的话注销再登录一次。

## 还原

```sh
cd ~/Pin-MacOS && sudo ./pin-macos.sh revert
```

`hosts`、系统级和用户级偏好设置、launchd 任务全部回到安装前。备份留在 `/Library/Application Support/pin-macos/`，确认没问题后自己删掉即可。

# 一个必须说清的取舍

Pin-MacOS 的作者在 README 里写得很直白：**它不会自动安装安全补丁**。

对停在 15.x 的机器，脚本支持按版本白名单放行当前大版本内的小更新（比如 15.8.3 → 15.8.4）和同代 Safari，建议每隔一两个月手动跑一次 `pin-macos.sh update`。

但对 12.7.6 来说情况更简单——Monterey 已经是最终版，**本来就没有后续小更新可收**。所以在这台机器上，Pin-MacOS 的作用就是纯粹消红点 + 防弹窗，正好对上需求。代价是系统确实不会收到任何安全修复，这是选择停在大版本的必然结果，不是工具的问题。

真要有朝一日改主意想升级，`revert` 之后正常走系统更新即可。

# 参考

- [Pin-MacOS - GitHub](https://github.com/hulatu/Pin-MacOS)
- [如何关闭 Mac 更新小红点（轻量版）](https://shaobingtongzhi.github.io/202401/f560541112fd.html)
- [确定你的 Mac 使用的是哪个 macOS 版本 - Apple 支持](https://support.apple.com/zh-cn/109033)
- [clear-system-update-badge.sh - GitHub Gist](https://gist.github.com/vokhactri/2c4926368ff8d3efd9f96a80040c1fbc)

红点这事，本质是"系统想让你升级"和"你不想升级"之间的拉锯。要么顺着它升，要么把它的嘴堵上——Pin-MacOS 属于后者，而且留了后悔药。
