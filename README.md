# TG WS Gate（TgWsGate）

包名：`io.github.muort521.tgwsgate`

免装 tg-ws-proxy 的 LSPosed / Vector 模块：在 Telegram 进程内嵌一个只监听本机回环地址的 MTProto 代理，把流量经 Cloudflare WebSocket 转发到 Telegram 服务器。基于 libxposed API 102，纯 Kotlin。

链路参考 [Flowseal/tg-ws-proxy](https://github.com/Flowseal/tg-ws-proxy) 项目；支持的开源 Telegram 版本为 [xiaobaiweinuli/Telegram](https://github.com/xiaobaiweinuli/Telegram)（包名 `org.telegram.messenger`）。

## 功能

- 把 tg-ws-proxy 的链路内置进模块：在 `org.telegram.messenger` 进程内启动本地 MTProto 代理（obfuscated2 + 16 字节 secret，仅监听 `127.0.0.1`），不需要再装 tg-ws-proxy 或手动配置代理；
- 上游走 `wss://kws<DC>.<Cloudflare 域名>/apiws`；Cloudflare 域名不可用时依次回退直连 `kws<DC>.web.telegram.org` 与 Telegram DC 的 443 原生 TCP；
- 默认内置 Flowseal/tg-ws-proxy 的 20 个 Cloudflare 转发域名（如 `pclead.co.uk`、`offshor.co.uk`）：按顺序尝试并记住最近可用的域名，遇到 HTTP 429 按 `Retry-After` 自动冷却并切换到下一个；
- 自动写入 Telegram 的代理配置，并 hook `ConnectionsManager.setProxySettings` / `ProxySettings.fromSharedPreferences` 防止被 Telegram 后续调用覆盖；
- 尊重 Telegram 自带的「使用代理」开关：首次运行默认开启，之后在 Telegram 里手动关闭就不会被强行打开；
- 在 Telegram「设置」列表中新增「TG WS Gate」入口，可逐行编辑 Cloudflare 域名，留空保存恢复内置域名列表，保存后对新连接立即生效；
- 16 字节 secret 首次运行随机生成并保存在模块私有存储，不收集任何数据。

## 使用

1. 安装本模块 APK；
2. 在框架（Vector / 新版 LSPosed）中启用模块，作用域勾选 `org.telegram.messenger`；
3. 强杀 Telegram 后重新打开，首次启动会自动开启代理；
4. 如需更换转发域名：Telegram「设置」→「TG WS Gate」，每行填写一个提供 `kws<DC>.<域名>` WebSocket 转发的 Cloudflare 域名（默认为内置的 20 个域名，例如 `pclead.co.uk`），支持直接粘贴 `wss://` / `https://` 链接；清空保存则恢复内置列表；
5. 想暂时关闭代理，直接关掉 Telegram 设置里的「使用代理」开关即可。

## 支持环境

- Android 8.0+（minSdk 26），targetSdk 37；
- 框架：支持 libxposed API 102 的框架（Vector，或新版 LSPosed）；
- 作用域：`org.telegram.messenger`；
- 目标应用：开源版 Telegram —— [xiaobaiweinuli/Telegram](https://github.com/xiaobaiweinuli/Telegram)，包名 `org.telegram.messenger`。

## 说明

- 默认内置的 Cloudflare 域名来自 [Flowseal/tg-ws-proxy](https://github.com/Flowseal/tg-ws-proxy) 公开源码中的域名池，不保证长期可用，建议在有条件时换成自己的 `kws<DC>.<域名>` 转发域名；
- 代理只监听 `127.0.0.1`，不对外暴露端口；模块自身不申请任何权限，也不收集任何数据；
- 本地代理与 Telegram 的连接均在本机进程内完成，调试日志写入 Telegram 私有目录 `files/tgwsgate.log`，不会上传。

## 源码

- 参考项目：[Flowseal/tg-ws-proxy](https://github.com/Flowseal/tg-ws-proxy)
- 支持的 Telegram 开源版本：[xiaobaiweinuli/Telegram](https://github.com/xiaobaiweinuli/Telegram)

## 下载

见 Releases 页面。