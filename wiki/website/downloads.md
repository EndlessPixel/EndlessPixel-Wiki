# 官方下载区

下载页在 `/downloads`，五张卡片按用途分类；资源包单独放在 `/downloads/resource-packs`。

![资源下载页](/screenshots/downloads.png)

## Minecraft Launcher

第三方启动器合集，GitHub 上那些主流的基本都收了。同一个启动器有多个版本时，点进去能看到各个 releases，按自己系统选就行。

启动器用不了或者报奇怪的错，去 `/downloads/launcher/{启动器的key}/issues` 提 issue。key 就是启动器在列表里的标识，从详情页地址栏看最准。

## EndlessPixel Modpack

服主自己维护的优化整合包，主要做客户端性能和体验优化。服务器玩法全靠插件提供，连锁挖掘、领地、粘液科技这些功能在服务端就有，不装整合包也能用。

`/downloads/modpack` 列出各个版本和对应的更新日志。选版本的时候注意看兼容的 Minecraft 版本，本服当前主推 26.3，跨版本兼容靠 ViaVersion，但客户端差太远还是容易出问题。

整合包出问题去 `/downloads/modpack/issues`，把报错原文和复现步骤贴上，别只说一句用不了。

## Modpack APP

一个下载工具，给整合包用的。如果你只是想快速拿到最新整合包，不想手动翻 GitHub releases，用这个会省事一些。

## 自定义下载

这个最灵活。输入任意 GitHub Releases 地址，工具会解析里面的文件生成一个下载页。想下载别的启动器或者模组，又不想记直链，可以走这里。

## 资源包

`/downloads/resource-packs` 是单独的资源包页，三组 zip 放进去后需在游戏内启用。

- **EndlessPixel 成就语言包 v3.0**：把成就和进度文本翻译成中文。进服时一般会由服务器自动下发，只有自动下载失败才需要手动装；手动下载地址是 `https://sys.epmc.qzz.io/public/EPALP-3.0.zip`。
- **Vane 物品材质包 v1.0**：自定义物品贴图，装上才会显示服务器自定义物品。不装也能玩，服务器不会强制。
- **ViaBackwards Plus 材质包 v2.7.1**：旧客户端连接较新服务器时的物品图标兼容贴图。基于原版资源包机制，不需要模组；通过组件数据识别新版本物品并补齐 2D 物品栏图标与手持 3D 模型。支持 1.21.4 至 1.21.11+；1.21.4 需要 ViaBackwards 与 ViaVersion 5.9.0 或更高版本。请放在资源包列表最底层，方便其它材质包覆盖。下载地址：`https://cdn.modrinth.com/data/v7n1ZsFg/versions/uKd900hN/ViaBackwards-Plus-v2-7.1.zip?mr_download_reason=standalone`。这是社区粉丝项目，不是 ViaBackwards 团队官方附加组件。

## 几个实际建议

第一次进服的话，官方整合包加上任意一个顺手的启动器就够了，不用每个下载项都装一遍。

客户端版本别追太新。本服兼容区间是 `1.7.2 ~ 26.3`，用 26.3 最稳妥。预发布版和快照可能有协议差异，玩着玩着掉线很烦。

下载慢可以换网络环境，或者看看 GitHub 那个源能不能直连。整合包体积不小，断网续传比反复重下省事。
