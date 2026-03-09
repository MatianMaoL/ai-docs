# OpenCode：程序员最爱的开源AI编程助手

Claude Code火了，但有个问题：它不开源。如果你想换个模型，想自己改改功能，想看看它到底是怎么工作的——对不起，做不到。

但OpenCode不一样。它是100%开源的，你想怎么改就怎么改，想用什么模型就用什么模型。

这就是我强烈推荐OpenCode的三个理由：

1. 完全开源，不被任何供应商绑架
2. 终端原生体验，速度丝滑
3. 客户端/服务器架构，远程操控不是梦

## 完全开源的自由

OpenCode最大的卖点就是自由。你不想用Claude了？没问题，换成OpenAI、Google，甚至跑本地模型都行。模型厂商倒闭了？换个就是了。

这种自由在AI时代太重要了。现在的AI模型迭代速度太快，今天的SOTA明天就被超越。如果你绑定在某个封闭的生态里，等着被收割就行。OpenCode让你始终保持选择权。

开源还有另一个好处：透明。你知道代码在干什么，你的数据去了哪里。对于把代码安全看得比命还重的程序员来说，这种掌控感无可替代。

安装也简单到爆炸。一行命令搞定：

```bash
curl -fsSL https://opencode.ai/install | bash
```

或者用包管理器：

```bash
brew install opencode           # macOS
scoop install opencode          # Windows
npm i -g opencode               # 任何系统
```

一分钟装完，立刻开始用。

## 终端原生体验

OpenCode是由neovim用户和terminal.shop的创建者开发的。这意味着什么？意味着它对终端用户界面的理解，不是那些做GUI工具的人能比的。

在终端里写代码，有一种在GUI里永远给不了的流畅感。你的手指永远不需要离开键盘，所有操作都是快捷键，所有操作都是毫秒级响应。

而且OpenCode原生支持LSP（Language Server Protocol）。这意味着什么？意味着你在任何语言上都能获得IDE级别的代码补全、跳转、重构功能。不是那种半吊子的支持，是真正的、完整的LSP支持。

OpenCode还内置了两个Agent：

- **build Agent**：默认的全功能开发Agent，什么都能干
- **plan Agent**：只读分析Agent，适合探索陌生代码库

双Agent设计太聪明了。当你面对一个不熟悉的代码库，先用plan Agent四处逛逛，搞清楚结构，再让build Agent动手改。比你瞎猫撞死耗子高效多了。

## 远程操控的想象力空间

OpenCode采用客户端/服务器架构。这听起来很技术，但实际上是个天才设计。

什么意思？就是OpenCode可以跑在你的电脑上，然后你从手机、平板、任何设备上远程控制它。

想象一下场景：你在路上突然想起代码有个bug，掏出手机连上OpenCode，用plan Agent查一下代码，找到问题所在，回家直接修复。

或者你在咖啡厅用平板浏览代码，发现需要加个功能，直接远程操作家里的电脑开始写代码。

这种架构让OpenCode不仅仅是个AI编程助手，它是个可以随时随地访问的编程工作站。

桌面应用也已经出了Beta版，支持macOS、Windows、Linux。不喜欢终端？装个桌面版，体验一样爽。

## 为什么你应该试试OpenCode

如果你是Claude Code用户，OpenCode给了你一个开源的替代方案。功能不输Claude Code，但你拥有完全的控制权。

如果你是AI编程工具的新手，OpenCode的极简安装和终端原生体验，会让你爱上在终端里写代码的感觉。

如果你是资深程序员，OpenCode的开源特性和双Agent设计，会让你的开发效率提升一个档次。

工具是为生产力服务的。OpenCode把自由、速度、智能融为一体，这正是我们程序员需要的。

试试吧。一行命令，开启你的AI编程新体验。

```bash
curl -fsSL https://opencode.ai/install | bash
```

官方网站：https://opencode.ai
GitHub：https://github.com/anomalyco/opencode
