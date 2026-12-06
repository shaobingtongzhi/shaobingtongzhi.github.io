---
title: 影视仓与LibreTV影视源配置
date: 2026-12-06
categories:
  - 实战
  - 影视相关
tags:
  - 影视仓
  - TVBox
  - LibreTV
  - 多仓
  - 苹果CMS
---

# 背景

影视仓（TVBox 系）和 LibreTV 都用 JSON 文件管理影视源，但两者配置格式并不通用。同一批资源站，要给两个客户端分别准备一份配置文件，再通过多仓订阅把它们串起来。本文记录这套配置的写法和踩过的坑。

# 服务器上的文件

配置文件统一放在服务器 `/www/nuc` 目录下：

```sh
[root@iZ8vbavbu5851xam8c6e6mZ nuc]# pwd
/www/nuc
[root@iZ8vbavbu5851xam8c6e6mZ nuc]# ls
dancang.json  dc.json  duocang.json  libretv.json
```

各文件用途：

| 文件 | 用途 |
|------|------|
| `duocang.json` | 多仓订阅入口，影视仓里添加的就是这个地址 |
| `dancang.json` | 影视仓单仓配置，供多仓里的"自用"订阅拉取 |
| `libretv.json` | LibreTV 用的源配置 |
| `dc.json` | 备用配置 |

# duocang.json（多仓订阅）

影视仓的多仓入口结构很简单，只有 `urls` 数组，每一项是一个子仓配置的地址和显示名：

```json
{
  "urls": [
    {
      "url": "https://ztha.top/TVBox/thdjk.json",
      "name": "📛挺好分享"
    },
    {
      "url": "http://39.99.149.236/nuc/dancang.json",
      "name": "自用"
    }
  ]
}
```

注意 `url` 指向的是**单仓配置文件本身**（JSON 文件的地址），不是采集站的 API 地址。影视仓切换仓库时，会重新请求这个 URL 拉取子配置。

# dancang.json（影视仓单仓配置）

这是给影视仓用的单仓配置。20 个苹果CMS 资源站，每个站点的字段必须齐全：

```json
{
  "sites": [
    { "key": "yaya", "name": "鸭鸭资源站", "type": 1, "api": "https://cj.yayazy.net/api.php/provide/vod", "searchable": 1, "quickSearch": 1, "filterable": 1 },
    { "key": "guangsu", "name": "光速资源站", "type": 1, "api": "https://api.guangsuapi.com/api.php/provide/vod", "searchable": 1, "quickSearch": 1, "filterable": 1 },
    { "key": "tianya", "name": "天涯影视资源站", "type": 1, "api": "https://tyyszyapi.com/api.php/provide/vod", "searchable": 1, "quickSearch": 1, "filterable": 1 },
    { "key": "haohua", "name": "豪华资源站", "type": 1, "api": "https://haohuazy.com/api.php/provide/vod", "searchable": 1, "quickSearch": 1, "filterable": 1 },
    { "key": "baofeng", "name": "暴风资源站", "type": 1, "api": "https://bfzyapi.com/api.php/provide/vod", "searchable": 1, "quickSearch": 1, "filterable": 1 },
    { "key": "jisu", "name": "极速资源站", "type": 1, "api": "https://jszyapi.com/api.php/provide/vod", "searchable": 1, "quickSearch": 1, "filterable": 1 },
    { "key": "niuniu", "name": "牛牛资源", "type": 1, "api": "https://api.niuniuzy.me/api.php/provide/vod", "searchable": 1, "quickSearch": 1, "filterable": 1 },
    { "key": "suoni", "name": "索尼采集站", "type": 1, "api": "https://suonizy.net/api.php/provide/vod", "searchable": 1, "quickSearch": 1, "filterable": 1 },
    { "key": "hongniu", "name": "红牛资源站", "type": 1, "api": "http://hongniuzy2.com/api.php/provide/vod", "searchable": 1, "quickSearch": 1, "filterable": 1 },
    { "key": "subo", "name": "速播资源站", "type": 1, "api": "https://subocj.com/api.php/provide/vod", "searchable": 1, "quickSearch": 1, "filterable": 1 },
    { "key": "feifan", "name": "非凡资源站", "type": 1, "api": "https://ffzy5.tv/api.php/provide/vod", "searchable": 1, "quickSearch": 1, "filterable": 1 },
    { "key": "modu", "name": "魔都资源站", "type": 1, "api": "https://www.mdzyapi.com/api.php/provide/vod", "searchable": 1, "quickSearch": 1, "filterable": 1 },
    { "key": "ikun", "name": "爱坤资源站", "type": 1, "api": "https://ikunzyapi.com/api.php/provide/vod", "searchable": 1, "quickSearch": 1, "filterable": 1 },
    { "key": "baidu", "name": "百度云资源站", "type": 1, "api": "https://api.apibdzy.com/api.php/provide/vod", "searchable": 1, "quickSearch": 1, "filterable": 1 },
    { "key": "360", "name": "360资源站", "type": 1, "api": "https://360zyzz.com/api.php/provide/vod", "searchable": 1, "quickSearch": 1, "filterable": 1 },
    { "key": "zuida", "name": "最大资源站", "type": 1, "api": "https://zuidazy.me/api.php/provide/vod", "searchable": 1, "quickSearch": 1, "filterable": 1 },
    { "key": "huya", "name": "虎牙资源站", "type": 1, "api": "https://huyazy.net/api.php/provide/vod", "searchable": 1, "quickSearch": 1, "filterable": 1 },
    { "key": "jinying", "name": "金鹰资源站", "type": 1, "api": "https://jyzyapi.com/api.php/provide/vod", "searchable": 1, "quickSearch": 1, "filterable": 1 },
    { "key": "iqiyi", "name": "爱奇艺资源站", "type": 1, "api": "https://iqiyizyapi.com/api.php/provide/vod", "searchable": 1, "quickSearch": 1, "filterable": 1 },
    { "key": "maotai", "name": "茅台资源站", "type": 1, "api": "https://mtzy5.com/api.php/provide/vod", "searchable": 1, "quickSearch": 1, "filterable": 1 }
  ]
}
```

字段说明：

| 字段 | 取值 | 作用 |
|------|------|------|
| `key` | 唯一字符串 | 站点标识，影视仓要求必填且唯一 |
| `name` | 站点名 | 界面显示 |
| `type` | `1` | 苹果CMS JSON API |
| `api` | HTTP(S) 地址 | 采集站接口地址，影视仓自动拼接搜索/列表参数 |
| `searchable` | `1` | 参与全局搜索 |
| `quickSearch` | `1` | 参与快速搜索 |
| `filterable` | `1` | 支持分类筛选 |

# libretv.json（LibreTV 源配置）

LibreTV 的格式更简单，只要 `name`/`type`/`api` 和三个搜索开关，**不需要 `key` 字段**：

```json
{
  "sites": [
    {
      "name": "鸭鸭资源站",
      "type": 1,
      "api": "https://cj.yayazy.net/api.php/provide/vod",
      "searchable": 1,
      "quickSearch": 1,
      "filterable": 1
    },
    {
      "name": "光速资源站",
      "type": 1,
      "api": "https://api.guangsuapi.com/api.php/provide/vod",
      "searchable": 1,
      "quickSearch": 1,
      "filterable": 1
    }
  ]
}
```

实际使用时把上面 20 个站点全部写入即可，字段和 `dancang.json` 一样，只是去掉 `key`。

# type 字段怎么填

网上说法混乱，按实测配置归纳：

| type | 协议 | api 写法 |
|------|------|----------|
| `0` | CMS XML | HTTP URL，常以 `/at/xml/` 结尾 |
| `1` | CMS JSON API | HTTP URL，如 `/api.php/provide/vod` |
| `3` | Spider 插件 | `csp_XXX` 类名或 `.js` 路径，需 jar 引擎 |
| `4` | 远程源聚合 | drpys/catvod 等 |

这批资源站全部是苹果CMS 的 JSON 接口，所以统一用 `type: 1`。有些文章把 type 3 说成"苹果CMS"，那是把新版插件源和传统 CMS JSON 接口混为一谈了——判断方法是看 `api`：填 HTTP URL 的用 1，填 `csp_xxx` 类名的才用 3。

# 踩坑记录

## 影视仓切换仓库报"解析失败"

现象：多仓里"挺好分享"正常，"自用"一切换就报解析失败。curl 直接访问子仓地址返回 200 + 合法 JSON，所以不是文件挂了。

排查过程绕了不少弯路，先后怀疑过 HTTP 明文被 Android 9+ 拦截、TLS 1.3 与安卓4 不兼容、缺少 `key` 字段、type 值填错——后来都被证据否掉了：对照的"挺好分享"同样是 TLS 1.3，在安卓4 上照样能用。

**真正原因**：影视仓对单仓配置里的站点字段是强校验。把 `searchable`/`quickSearch`/`filterable` 三个字段精简掉之后，切换仓库就直接在解析阶段失败。补齐这三个字段后恢复正常。

所以给影视仓写配置，别为了"精简"删字段——`key` 和三个搜索开关都要保留。

## flags / rules / parses 要不要写

不需要。这三个是可选的顶层字段，缺失时影视仓按空值处理，不影响站点加载。

## 站点可用性

20 个源里实测有 4 个经常连不上：暴风、爱坤、索尼采集站、最大资源站（超时或 DNS 不可达）。配置里保留不影响其它源，只是这几个点开没内容。

# 部署

把这几个 JSON 传到服务器 `/www/nuc`，影视仓里添加多仓地址：

```
http://39.99.149.236/nuc/duocang.json
```

LibreTV 里直接填单仓地址：

```
http://39.99.149.236/nuc/libretv.json
```

改完配置记得在客户端清缓存或删掉重新添加，部分版本会缓存失败结果。
