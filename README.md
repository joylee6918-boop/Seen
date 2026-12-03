# Seen

一个用 SwiftUI 写的 AI 陪伴日记。

记下今天吃了什么、睡了多久、心情几分，把记录变成可以被读到、被回应的生活片段。你可以把 Seen 改成自己的版本，让它成为属于你和你在乎的人的东西。

> **2026-12-04 重新整理的公开源码快照。** 本仓库从干净的初始提交开始，不包含旧开发历史、私人称呼、签名身份、服务器配置、聊天或健康数据。当前提供 iOS 客户端源码，**不附带 Purr 后端实现或公共 AI 服务**。

## 功能

- **小纸条与留言**：展示配置的后端返回的 AI 留言。
- **快捷记录**：饮食、休息、心情和身体状态。
- **记录页**：睡眠、运动、经期、习惯与灵感。
- **HealthKit**：经授权读取睡眠、HRV、心率、步数、活动能量、站立时间等数据。
- **趋势与日历**：回看本地记录和健康指标。
- **桌面小组件**：通过 App Group 共享本机快照。

部分陪伴文案是客户端内置模板，不代表模型刚刚读取或回应了你的记录。真实 AI 留言与云端同步需要自行提供兼容后端。

## 环境与构建

- Xcode 26.5+、iOS 26.5 SDK+；本次无签名编译使用 Xcode 27。
- HealthKit 与 Apple Watch 数据需要相应设备、能力与授权。
- 本仓库没有维护者的签名配置或安装包。

```sh
git clone https://github.com/joylee6918-boop/Seen.git
cd Seen
open "'拾光'.xcodeproj"
```

工程文件仍保留早期原型名“拾光”，公开项目名为 Seen。

真机运行前，在 Xcode 中：

1. 为 App、Widget 和测试 target 设置你自己的 Apple Developer Team。
2. 把 `com.example.seen` 及其 `.widget`、`.tests`、`.uitests` 标识换成自己的唯一 Bundle ID，Widget 保持 App 的前缀。
3. 将两份 entitlements、`'拾光'/WidgetSnapshotStore.swift` 和 `SeenWidget/SeenWidget.swift` 中的 `group.com.example.seen` 一起改成自己的 App Group，并为 App 与 Widget 启用该组。
4. 确认 HealthKit capability，选择真机运行。

无签名模拟器编译：

```sh
xcodebuild -project "'拾光'.xcodeproj" -scheme "'拾光'" \
  -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO build
```

没有后端时可以使用本地日记；模拟器编译不代表健康读取、小组件、云端或真机功能已经验收。

## 可选云端配置

优先在 App 的「隐私与安全」中填写你自己部署的 HTTPS 服务地址与独立 Bearer token。仓库中的 `CloudConfig.example.plist` 仅为占位示例，不连接维护者的服务。

开发时也可自行复制示例：

```sh
cp "'拾光'/CloudConfig.example.plist" "'拾光'/CloudConfig.local.plist"
```

`CloudConfig.local.plist` 被 Git 忽略，但放在 App 资源目录里的配置可能被打进安装包。不要分发含真实凭据的包；公开源码、安装包和 Git 历史都需要分别检查。

当前客户端在配置有效且未关闭上传时会同步记录。请在填写配置前检查上传开关；关闭上传不等于删除后端已保存的记录。当前 token 保存在设备 UserDefaults 或本地资源文件中，不是专门的 Keychain 凭据存储；请按自己的安全需求审查后再使用。

### 后端协议参考

本仓库没有 `purr/app.py` 或 `reactions.py`，不能直接运行旧文档中的 Purr 部署命令。接口请求结构以 `'拾光'/CloudSync.swift` 为准；后端需由使用者自行实现或另行提供。

除服务自行定义的健康探针外，记录与留言接口应要求 `Authorization: Bearer <token>`：

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| `POST` | `/records` | 快捷记录和 HealthKit 快照 |
| `POST` | `/moods` | 心情记录 |
| `POST` | `/workouts` | 运动记录 |
| `POST` | `/habits` | 习惯记录 |
| `POST` | `/inspirations` | 灵感或待办 |
| `GET` | `/messages` | 留言历史、未读或增量拉取 |
| `POST` | `/messages/read` | 标记已读 |

删除与补充接口请一并对照客户端实现。服务端必须自行实现鉴权、校验和持久化；这些不由本仓库提供。

## 隐私与发布边界

- 仓库不附带真实记录、个人头像或截图、登录凭据、服务器地址与签名材料。
- HealthKit 数据在系统授权后读取；是否上传还取决于 App 的云端配置与上传开关。
- 天气功能通过 Open-Meteo 查询，会在位置授权后向该服务发送用于查天气的坐标；它不是离线天气。第三方服务有自己的使用条款。
- 本地记录使用 SwiftData；App Group 用于 App 与 Widget 共享快照。
- 关闭权限或同步不会自动删除已上传数据及备份。Seen 不是医疗软件，也不是经独立审计认证的安全产品。
- 后续发布检查见 [PRIVACY.md](PRIVACY.md)。

## 致谢

Seen 是一个个人项目，也是在多种 AI 协作下逐步完成的实验。

- Fable5 参与产品方向、情感基调与早期回应设计。
- GLM5.2 参与 SwiftUI 原型和功能实现。
- Claude Opus4-6 参与早期后端与文档工作；后端未包含在此快照中。
- Codex 参与代码审查、修复、UI 调整和公开源码整理。

最终代码、取舍和发布由 **joylee6918-boop** 维护。

## 许可

Copyright (c) 2026 joylee6918-boop

本次公开版本以 [PolyForm Noncommercial 1.0.0](LICENSE) 发布。**允许许可规定的非商业用途；商业使用须事先取得维护者的明确书面授权。** 个人学习、自用、非商业修改与分享等允许范围以许可证原文为准。这是非商业的源码可用项目，不是允许自由商用的 OSI 开源许可，也不自动要求所有修改公开。

商用许可申请可通过本仓库 Issue 联系维护者；提出申请、源码公开可见或未获回复均不构成授权。完整范围与无担保声明见 [COPYING.md](COPYING.md)。

旧版本曾以 MIT 发布；已经合法获得的旧版 MIT 授权不因本次换证或仓库重建而撤销，已按 MIT 发布的相同代码仍可按原许可使用（包括商用）。本次新增修改按 PolyForm Noncommercial 1.0.0 提供，不宣称能追溯收回旧版本的许可。
