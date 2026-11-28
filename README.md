# notation for TerraMaster TOS

使用证书信任策略签名和验证 NAS 镜像仓库里的 OCI 制品。上游开发者为 Notary Project contributors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-notation/releases)

```sh
notation verify registry.example.test/app/image:latest
```

先配置组织认可的签名证书和信任策略，并用实际仓库地址替换示例。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [官方 Release](https://github.com/notaryproject/notation/releases/tag/v1.3.2) · [对应版本源码](https://github.com/notaryproject/notation/tree/v1.3.2)
