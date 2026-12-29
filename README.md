# nova-app-store

Nova OS 应用商店（app.store）的**云端目录**。商店只负责界面与安装流程，应用清单、版本号、更新说明、安装包地址全部由这里的 `catalog.json` 下发，所以：

- 改这里的文件 → 手机上的商店刷新一次就能看到新版本 / 新应用 / 新说明；
- 商店自身也走这条通道，把 `store.versionCode` 改大就会给老版本推「商店更新」。

## 商店里已写死的两个地址

```
https://cdn.jsdelivr.net/gh/cxcc012/nova-app-store@main/catalog.json   # 优先
https://raw.githubusercontent.com/cxcc012/nova-app-store/main/catalog.json  # 备用
```

两个地址都是固定路径，内容可随时改；商店取不到云端时会退回本地缓存并提示。

## 目录结构

| 文件 | 说明 |
| --- | --- |
| `catalog.json` | 应用清单 + `store` 段（商店自身的版本与安装包地址） |
| `apps/*.apml` | 安装包（本仓库只放清单，包体托管在直链站点，约一年有效） |

每条应用的关键字段：`id`、`version`、`versionCode`（整数，越大越新）、`description`、`changelog[]`、`package`、`featured`、`new`。

## 发版流程

1. 改应用 `manifest.json` 的 `version` / `versionCode`（必须比旧的大），重新打 `.apml`；
2. 覆盖上传同名安装包（或换成新直链，同步改 `package`）；
3. 改本条 `changelog`，提交这个仓库的 `catalog.json`；
4. 手机商店点右上角刷新 → 该应用出现「可更新 旧版 → 新版」。

商店自身升级：把 `store.versionCode` 改大、`store.package` 换成新商店包，提交即可。

## 换成自己的托管

`package` 支持相对路径（如 `apps/计算器.apml`），把 `catalog.json` 与 `apps/` 一起传到自己站点，地址保持相对关系，商店里把「云端目录地址」改成你的 `catalog.json` 即可，不用改 JSON。

> 直链包体（envs.sh）是临时托管，长期使用建议把 `apps/` 一起放到 GitHub Pages / OSS / 自己的服务器。
