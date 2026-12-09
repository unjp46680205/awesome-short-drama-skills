# 小遇 Xiaoyu：开源数字人陪伴 App（hsuehly/xiaoyu）

来源：余小财 @Huahuazo X 帖（2026-12-08）https://x.com/Huahuazo/status/2130311940505305420
仓库：https://github.com/hsuehly/xiaoyu
核实日期：2026-12-09（GitHub API + README 原文）

## 是什么

Flutter 开发的数字人陪伴 App（iOS / Android 双端）：上传一张照片定制形象，写人设、选音色，就能和这个数字人实时语音/视频通话，还能发文字、触发快捷动作。当前版本 0.1.0+1，内测中。

## 核实数据

- 771 stars / 166 forks；AGPL-3.0-only；Dart/Flutter
- 2026-11-13 建仓，最后提交 2026-12-02，个人开发者 hsuehly，仓库结构完整（lib/android/ios/docs 齐全，有 CI 自动发布）

## 关键真相：App 只是壳，实时数字人是云端付费的

- 实时形象与通话走 **Vidu S2-Avatar 实时版**（声网 Agora 传输），必须自备 Vidu API Key 且账户有余额，按 Vidu 平台计费；App 本身免费开源 ≠ 用起来免费
- 音色来自千问与豆包（豆包国内版支持语音与快捷动作，暂不支持文字对话和通话中换音色）
- 通话需保持 App 在前台

## 功能与未开放项

- 已有：照片定制形象（单人 PNG/JPG/WebP <20MB）、人设提示词（上限 5 万字）、音色分类试听、全屏实时通话、快捷动作、本地历史记录
- 未开放（内测）：知识库导入、记忆管理、App 内声音克隆、组件版

## 安装

- Android：Releases 里有 APK；支持 Android 8.0+
- iOS：只有未签名 IPA，需自行重签；iOS 15+
- 开发环境 Flutter 3.50.0 / Dart 3.14.0

## 定位

与 LiveTalking、SoulX-FlashHead 那条自建实时数字人路线相比，这条是「现成 App + 云端 API」的轻路线：零 GPU、手机上就能跑，代价是按量付费且形象数据要过 Vidu 平台。适合先低成本体验实时数字人陪伴/通话形态，再决定要不要自建。
