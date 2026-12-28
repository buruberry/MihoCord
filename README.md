# MihoCord

基于 [Mihomo](https://github.com/MetaCubeX/mihomo/tree/Alpha) 的**覆写脚本与配置文件**，同时适配 mihomo 与 [Concord](https://github.com/concord-net/concord)（[FlClash](https://github.com/chen08209/FlClash) 新内核）双内核。

本仓库**优先维护 Concord（FlClash）**，同时**兼容 mihomo / Clash 系客户端**。

> [!IMPORTANT]
>
> - ⚠️ 使用脚本或配置时，请关闭代理软件的 DNS 覆写功能，以确保功能正常。
> - 脚本仅用于覆写机场提供的配置文件，请勿用于覆写自行编写的配置。
> - 在 Windows 上如需解决 DNS 泄露，需关闭系统“智能多宿主名称解析”，或在代理软件中开启 [严格路由](https://wiki.metacubex.one/config/inbound/tun/#strict-route)。

## 维护定位

- **Concord 侧**：由本仓库自行维护，按个人使用习惯调整 `Script/concordScript.js`、`Script/concordScriptLite.js`、`Config/concordConfig.yaml`、`Config/concordConfigLite.yaml`。
- **mihomo 侧**：定期从上游 [AIsouler/MyClash](https://github.com/AIsouler/MyClash) 同步 `Script/mihomoScript.js`、`Script/mihomoScriptLite.js`、`Config/mihomoConfig.yaml`、`Config/mihomoConfigLite.yaml`，尽量保持兼容。
- **共同资源**：`Rules/`、`Icons/`、`Docs/` 按需随上游更新。

## 特色功能

- 🧩 **丰富的分流策略组**：内置 AI、YouTube、Google、Telegram、Steam、Netflix、Spotify 等常用分流组，可按需启用。
- 🎨 **精美图标**：策略组采用精心绘制的 SVG 图标，支持无损缩放与高清渲染，任意尺寸下均保持清晰（*后期会更换新的图标*）。
- 🌏 **地区节点自动分组**：自动识别香港、日本、美国、新加坡、台湾等地区，并生成对应策略组。
- 🧹 **节点智能整理**：自动补国旗、优化节点名称、过滤无效节点，并按倍率自动分类。
- ✨ **精准国内外分流**：区别于常见的 `cn-domain,直连` 分流方案，本仓库采用优化后的 `cn-ip,直连` 作为兜底规则，结合 `cn-domain` 国内 DNS 分流，减少国内流量误走代理、国外流量误判直连的情况，让分流更精准。
- 🪶 **轻量规则方案**：采用 `rule-set` 按需加载规则，减少配置体积与内存占用。
- 🛡️ **无 DNS 泄露**：DNS 配置与路由规则配套设计，解决 DNS 泄露问题。
- 🔧 **私有 DNS 自动处理**：自动处理机场私有 DNS 与节点域名 hosts 映射，无需手动修改，完整流程见 **[DNS 与 hosts 处理流程](Docs/DNSProcessingFlow.md)**。
- 🪜 **高级代理功能**：支持自定义节点、链式代理、IPv4 / IPv6 优先及国外 QUIC 屏蔽。
- 📱 **适配 Bettbox 图形化配置**：可在 Bettbox 图形界面中开关策略组和功能选项；FlClash 因目前版本没有图形化配置界面，只能通过配置资源找到脚本进行手动修改。

---

## 使用方法

提供**全量版**和**精简版**，两者功能基本一致，仅策略组数量不同：

- **全量版**：包含完整的分流策略组，适合需要精细分流的用户。
- **精简版**：仅保留常用分流策略组，配置更加简洁。

### 覆写脚本

按内核与版本选择复制对应的脚本链接，导入到客户端即可。导入步骤见下方「脚本导入教程」。

#### FlClash（Concord 内核）脚本（优先维护）

FlClash 新版已切换为 Concord 内核，与 mihomo 版的差异见 **[FlClash（Concord 内核）兼容性说明](Docs/FlClashConcord.md)**。

- **全量版**

```text
https://raw.githubusercontent.com/buruberry/MihoCord/main/Script/concordScript.js
```

- **精简版**

```text
https://raw.githubusercontent.com/buruberry/MihoCord/main/Script/concordScriptLite.js
```

> [!TIP]
> 国内用户如果无法直连 `raw.githubusercontent.com`，推荐使用 **gh-proxy 加速链接**，通过客户端「URL 导入」即可：
>
> - **全量版（gh-proxy 加速）**
>
> ```text
> https://gh-proxy.org/https://raw.githubusercontent.com/buruberry/MihoCord/main/Script/concordScript.js
> ```
>
> - **精简版（gh-proxy 加速）**
>
> ```text
> https://gh-proxy.org/https://raw.githubusercontent.com/buruberry/MihoCord/main/Script/concordScriptLite.js
> ```

#### mihomo / Clash 系客户端脚本（兼容维护）

适用于 Clash Meta、Clash Verge Rev、Mihomo Party 等支持脚本覆写的 mihomo 内核客户端。

- **全量版**

```text
https://raw.githubusercontent.com/buruberry/MihoCord/main/Script/mihomoScript.js
```

- **精简版**

```text
https://raw.githubusercontent.com/buruberry/MihoCord/main/Script/mihomoScriptLite.js
```

#### 脚本导入教程

**FlClash（Concord 内核）导入步骤：**

1. 打开 FlClash，进入「配置」页面，选中你的机场订阅。
2. 长按进入该配置的编辑页，点进「扩展」前往「配置脚本」。
3. 在「脚本」页面 → 添加「通过 URL 导入」。
4. 粘贴上面对应的 Raw 链接，保存。
5. 返回扩展页面，把扩展脚本切换选中「对应的脚本」，然后立即应用配置并重启内核。
6. 到「工具」确认 DNS 覆写项留空。

**Clash 系客户端（Clash Meta、Clash Verge Rev、Mihomo Party 等）通用导入步骤：**

1. 打开客户端的「订阅 / 配置」页面。
2. 找到「覆写 / Override」入口。
3. 类型选择「JavaScript」，粘贴对应的 Raw 链接并保存。
4. 重新下载 / 更新一次订阅，让脚本执行并改写配置。

#### DNS 处理（脚本核心特色功能）

越来越多的机场开始使用私有 DNS 解析节点域名，普通公共 DNS 无法正确解析；更有甚者通过 hosts 映射节点域名，再通过本地监听回环到 DNS 解析，普通覆写手段根本无法处理。

本项目脚本针对以上情况做了完善处理，避免覆写后节点无法解析或被解析到垃圾线路（也就是常说的内鬼组）。如果遇到解析问题请反馈。完整流程（私有 DNS 提取、hosts 改写判定、策略补齐与压缩）见 **[DNS 与 hosts 处理流程](Docs/DNSProcessingFlow.md)**。

#### 脚本可配置功能

FlClash 当前版本暂无图形化配置界面，需在「配置资源」中找到脚本后手动修改；Bettbox 可通过图形化界面管理策略组、节点处理、分流、网络、高级和兼容选项。

### 配置文件

配置文件与覆写脚本的整体效果基本一致，但由于 YAML 是静态配置，无法像脚本那样灵活处理，因此存在以下限制：

- 没有自定义配置项。
- 无法根据节点动态生成地区策略组，未匹配到节点的地区会回退到 `REJECT`。
- 使用私有 DNS 或 hosts 节点域名映射的机场，需要手动写入配置。

导入后需在 `proxy-providers` 中把 `provider1` 的 `url` 换成你的订阅链接（订阅需要解密时再填 `age-secret-key`）。

#### FlClash（Concord 内核）配置

- **全量版**

```text
https://raw.githubusercontent.com/buruberry/MihoCord/main/Config/concordConfig.yaml
```

- **精简版**

```text
https://raw.githubusercontent.com/buruberry/MihoCord/main/Config/concordConfigLite.yaml
```

#### mihomo / Clash 系客户端配置

- **全量版**

```text
https://raw.githubusercontent.com/buruberry/MihoCord/main/Config/mihomoConfig.yaml
```

- **精简版**

```text
https://raw.githubusercontent.com/buruberry/MihoCord/main/Config/mihomoConfigLite.yaml
```

---

## Star History

[![Star History Chart](https://api.star-history.com/chart?repos=buruberry/mihocord&type=date&legend=top-left)](https://www.star-history.com/?repos=buruberry%2Fmihocord&type=date&legend=top-left)

## 致谢

本仓库基于 [AIsouler/MyClash](https://github.com/AIsouler/MyClash) 的覆写脚本与配置思路整理而来，进行二次维护，保留原作者署名与 **MIT License（MIT 许可证）**。

感谢以下项目以及所有上游项目：

- [dahaha-365/YaNet](https://github.com/dahaha-365/YaNet)
- [YiXuanZX/rules](https://github.com/YiXuanZX/rules)
- [appshubcc/bett-rules](https://github.com/appshubcc/bett-rules)
- [Koolson/Qure](https://github.com/Koolson/Qure)

## 支持项目

如果这个项目对你有帮助，欢迎点一个 **Star（收藏/点赞）** 支持一下。

遇到 BUG 或有建议，欢迎提交 **Issue（议题/问题反馈）**：

https://github.com/buruberry/MihoCord/issues

## License

[MIT License](LICENSE)