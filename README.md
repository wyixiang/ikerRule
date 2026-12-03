# ikerRule

ikerRule 是供 PersonalTunnel Windows 和 Android 客户端同步的公开分流规则。读取规则无需登录。

- [查看规则](rules/ikerRule.yaml)
- [下载原始 YAML](https://raw.githubusercontent.com/wyixiang/ikerRule/main/rules/ikerRule.yaml)
- [日志摘要 v1 和两端操作](logs/README.md)

Windows 客户端可运行 `PersonalTunnel.Cli.exe rules update --github`。Android 客户端在「配置」选择「从 GitHub 收取」。客户端校验并保存新配置后，下次连接时读入新规则。

本文件使用 Mihomo 的有序 `rules` 片段。其他应用如果支持这类片段，可以将 `PROXY` 映射到自己的代理组，并准备对应的 GeoIP 和 GeoSite 数据。保留首条匹配优先、Windows 本机例外的插入标记 `# personal-overrides` 与末尾两条 `MATCH` 的顺序。

维护者只把审核通过并适用于多设备的规则发布到这里。日志行、摘要、订阅、凭据和具体设备的例外留在本机或授权的私有审核目录。
