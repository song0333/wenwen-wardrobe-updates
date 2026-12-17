# 文文衣橱更新渠道

这里只放文文衣橱的公开更新清单和正式安装包，不放源码。

- `channels/stable/manifest.json`：稳定渠道清单
- `channels/stable/manifest.json.sig`：清单的 Ed25519 签名
- `channels/test/manifest.json`：测试渠道清单
- `channels/test/manifest.json.sig`：清单的 Ed25519 签名
- APK 在本仓库 Releases 中下载

App 会先校验清单签名，再校验安装包 SHA-256 和应用签名。校验不通过时不会安装。
