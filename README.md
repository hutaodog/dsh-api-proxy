# dsh-api-proxy

DeepSeek Harness 的 API 域名代理插件。导入 Clash/mihomo 订阅，由插件管理本机 mihomo；指定域名走所选节点，其余域名按 `MATCH,DIRECT` 直连。无需 TUN，也不修改 Windows 系统代理。

当前版本：**1.1.2**。支持当前 Desktop，已完成真实 Nano 连接验证；新安装默认包含 Command Code、GitHub、Google 和 X 的常用域名。

## 兼容范围

| 项目 | 范围与证据 |
|---|---|
| 当前安装的 Desktop | 0.2.2-rc.5；使用实际 Electron/ASAR 中的 Cordis、Loader、schema 和 HTTP proxy 包测试 |
| 最新官方预发布版本 | 0.2.3-alpha.3；使用该版本实际宿主依赖测试，前端按官方 settings slot 源码核对 |
| Node | 24.9.0 或更新；测试使用 24.21.0 |
| 核心自动下载 | Windows x64、ARM64；固定 mihomo v1.19.32，先验官方 SHA-256，再解压、检查版本和导入 |
| Nano 可选功能 | Windows、64 位 Python、用户提供的兼容厂商 DLL；默认关闭 |

兼容验证覆盖宿主启用、volatile 设置更新、路由注册、原生 fetch 代理切换与恢复、卸载取消。使用官方摘要匹配的真实 mihomo v1.19.32 验证配置检查、控制器鉴权、固定选点与域名分流；1.1.1 继续在独立进程与临时 DSH_HOME 中使用用户授权的 Nano 订阅和本机厂商 DLL，实际启动 23 个专属节点入口，选定可用专属节点完成 HTTPS 204 与无凭据 OpenAI API 401 探测。网络节点可用数随时间变化；没有真实 GUI 渲染验收。

## 安装和使用

在 Desktop 的 **设置 → 插件** 中添加本地包或已发布包，再启用它。此交付的本地包名为 `dsh-api-proxy-1.1.2.tgz`；支持 npm 安装规格的输入框可使用 `file:<安装包绝对路径>`。通过当前 profile 的插件管理器安装，无需手工修改 profile 配置文件。新增客户端模块后刷新当前桌面页面。

1. 打开 **设置 → API 代理**，下载 mihomo，或填写一个可信的本地 mihomo 路径导入。替换核心前先关闭代理。
2. 填写 Clash/mihomo 订阅，保存并刷新节点。
3. 检查默认域名清单，并按需增删，例如额外加入 `api.openai.com, api.anthropic.com`。支持逗号、空白、分号分隔；粘贴完整 HTTP/HTTPS URL 会提取域名。大小写、通配符前缀、国际化域名和重复项会规范化。
4. 选择 `select` 策略组。没有任何分组的普通 `proxies` 订阅会自动生成 `PROXY` 组。
5. 选择自动或固定节点，然后开启代理。开启失败不会保存成“已开启”。

新安装默认包含以下 16 个域名后缀。代理总开关仍默认关闭；升级时已保存的自定义列表或显式空值不变。

| 服务 | 默认域名后缀 |
|---|---|
| Command Code | `commandcode.ai`（包含 `api.commandcode.ai`） |
| GitHub | `github.com`、`githubusercontent.com`、`githubassets.com`、`github-cloud.s3.amazonaws.com`、`github.io`、`ghcr.io` |
| Google | `google.com`、`google.com.hk`、`gstatic.com`、`googleusercontent.com`、`googleapis.com` |
| X / Twitter | `x.com`、`twitter.com`、`twimg.com`、`t.co` |

域名后缀同时覆盖域名本身及子域名，例如 `github.com` 已覆盖 REST/GraphQL 的 `api.github.com` 和上传的 `uploads.github.com`。仅命中规则的目标走代理，其余继续直连；主动清空后全部直连。域名字段不接受 IP、端口、mihomo 规则文本或其他协议的 URL。

网页抓取、搜索和 HTTP MCP 按请求目标及其客户端是否使用 DSH 代理来决定路径。独立 `git`、`gh` 或 SSH 不会仅因为域名在列表里就自动使用本插件，需单独配置相应代理。

- **自动模式**：每次启动或重载时测速，选择最快的可用真实节点并固定；排除 DIRECT、REJECT、子分组和未知名称。全部失败时保留明确错误，不安装一个不可用的代理。
- **固定模式**：保存指定节点，每次启动、刷新订阅或应用规则后重新选中它；节点不存在或不属于该组时报告错误。
- **应用设置**：关闭时只保存；运行时重启核心并重新应用节点策略。重载会中断当时经过该核心的连接。

此插件使用 Harness 的全局 HTTP dispatcher。显式自带 dispatcher 的客户端、独立 worker、`node:http` 遥测等是否遵循它，取决于 Harness 和调用方本身；没有保证所有网络工具都会经过插件。

## Nano 可选内核

提供本机客户端目录中的兼容 `libcore.dll`，按需设置 Python、AES key/iv 和 User-Agent。没有默认的机器专用目录。设置为空时可以读取数据目录中的 `nano.key`，或保留原有的本机快照探测逻辑。

Nano 子进程与 mihomo 分开管理，订阅超时和取消会及时清理；停机后清除内存中的解密配置。PID 回收会复核进程创建时间、解释器、脚本、配置路径和随机 owner token，旧版纯数字 PID 不会直接用于杀进程。

公开构建使用 Pyarmor 保护 Python 宿主，`lib/nanocore/runtime.json` 标明所需 Python 次版本。本次 Windows 构建使用 **64 位 Python 3.11**；自动发现会跳过不兼容版本。仅使用普通 mihomo 功能时无需 Python。源码版本没有该元数据限制。

## 设置与本地数据

设置通过 Harness 官方 `configEditor` 保存到当前 entry，并使用 volatile Config 在原实例中更新；客户端以宿主返回的已保存快照为准。密钥值不会通过插件状态接口回传。`role('secret')` 是界面提示，不代表配置文件已经加密。

核心和缓存仍放在 `$DSH_HOME/api-proxy/`：

| 内容 | 用途 |
|---|---|
| `mihomo.exe` / `mihomo` | 核心程序 |
| `config.yaml` | 生成的核心配置，包含节点凭据 |
| `subscription.yaml` | 订阅原文缓存 |
| `nodes.json` | 节点索引、订阅 URL 哈希和缓存正文哈希 |
| `mihomo.log` | 核心运行日志 |
| `mihomo.pid` | 本次进程 PID 标记；不据此杀未验证的进程 |
| `nanocore/`、`nanocore.log`、`nanocore.pid` | 可选内核的数据、日志和进程身份 |
| `nano.key` | 可选的本机密钥文件，格式为 `{"key":"…","iv":"…"}` |

同一 DSH_HOME 下的多个 Harness 实例仍应只启用一个插件实例，数据目录尚未按 profile 分离。旧版异常退出的 mihomo 若仍在运行，需要自行确认身份后结束；此版选择保留无法验证的进程，避免 PID 复用误杀。

## 开发与验证

以下测试和构建命令面向维护者的源码工程；公开仓库与安装包仅包含受保护的运行文件，不包含 `verify/` 或源码构建工具。源码工程安装依赖后运行：

```powershell
node verify/desktop-regression.mjs
node verify/dispose-config-write.mjs
node verify/client-logic.test.cjs
node verify/nanocore-offline.mjs
node verify/nanocore-lifecycle-offline.mjs
python verify/nanocore-host-offline.py
```

实际宿主契约测试在独立进程中使用指定运行时：

```powershell
$env:DSH_TEST_RUNTIME = '<包含实际 Harness 依赖的包根目录>'
node verify/runtime-compat.mjs
```

它创建临时 DSH_HOME、真实本地 HTTP 服务和真实 Cordis/Loader，检查 live config、代理与卸载。configEditor 的测试边界转交给实际 Loader 更新，不会写入用户 profile。旧的 `host-sim`、`nanocore-sim` 会使用真实外部资源，不属于本次离线回归；旧 React/DOM 模拟器没有用于验收。

保护构建需要 javascript-obfuscator 与已安装的 Pyarmor：

```powershell
$env:BUILD_PYTHON = '<已安装 Pyarmor 的 64 位 Python 路径>'
node scripts/build-desktop.mjs
```

构建在 `dist` 下创建新目录，不覆盖源码或此前构建；移除测试导出、不生成 sourcemap，Python 保护失败会终止。安装包中包含中英文插件描述、图标和 bundle 配置。

## 已知限制

- 只接受已展开 `proxies` 的 Clash/mihomo 订阅。`proxy-providers` 和 base64/v2ray 订阅会明确报错。
- 固定/自动节点选择需要 `select` 组；不直接控制 `url-test`、`fallback`、`load-balance` 组的自动行为。
- 本地导入核心会执行其版本探针，应选择可信的 mihomo 文件。SHA-256 固定校验只用于插件自动下载的官方版本。
- 已实测本机 Nano DLL 与本次授权订阅；不保证其他客户端版本、订阅或未来密钥轮换兼容。裁剪远程 rule-set 后会移除无剩余引用的 `http_clients`，仍被 DNS 等引用的定义保留。
- 非 Windows 平台、Windows ARM64 和 alpha.3 完整桌面界面没有本机运行验收。

## 许可

MIT。mihomo 是独立的 GPL-3.0 核心，安装包不包含它。Nano 功能使用用户自己提供的兼容厂商 DLL，安装包同样不分发该 DLL。
