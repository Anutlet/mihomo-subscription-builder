# mihomo-subscription-builder

[English](README.md) | 中文版本

一个 Muse skill，教 agent 从零搭建自托管的 Mihomo 订阅系统：按应用分流、身份流量固定出口、落地链路挂在前置后面、GitHub Actions 自动重编。

## 里面有什么

- `SKILL.md` —— 方法本身。什么时候用、架构总览、怎么写策略、怎么写构建器、小火箭导出器、订阅下载器、怎么接自动化、怎么验收、以及踩过的坑。
- `skill.yaml` —— skill 描述文件（名字、标题、描述、分类）。
- `references/groups-rules-dns.md` —— 精确规格，照着就能复现：21 个组的成员与默认、规则发射顺序、域名清单、顶层字段、DNS 块、监听器、产物清单、验收清单。

## 安装

把这个仓库复制到你的 Muse 自定义 skill 文件夹，命名为 `mihomo_v2_routing`：

```bash
mkdir -p ~/workspace/custom-skills/mihomo_v2_routing
cp SKILL.md skill.yaml ~/workspace/custom-skills/mihomo_v2_routing/
cp -r references ~/workspace/custom-skills/mihomo_v2_routing/
```

然后让 Muse 搜索它，比如搜 "mihomo subscription"，按 skill 的步骤在你自己的仓库里搭建这套系统。

## 它能搭出什么

- 一个 Python 构建器，把机场 Clash 订阅、自建节点和落地合并成按应用分流的配置
- 21 个 select 分组（按应用、按地区、按账号固定出口）
- 固定规则顺序，末尾恰好一个 MATCH，失败即停的校验
- fake-ip DNS 块，解析器出口显式指定
- macOS、Linux、Android 用的 Mihomo YAML，iOS 用的 Shadowrocket 配置，以及一份构建报告
- GitHub Actions 定时重编，订阅下载失败时有缓存节点兜底

## 需要你自己准备

你自己的机场订阅、落地账号和 VPS 节点。这个仓库里没有任何密钥、订阅链接和账号密码。这些都放在你自己仓库的 GitHub Secrets 里，永远不写进代码、文档和聊天记录。

## 许可证

MIT，见 [LICENSE](LICENSE)。
