# 路由日志摘要 v1

Windows 与 Android 可以交换同一格式的路由摘要。摘要仍包含访问目标，请放在授权的私有审核目录。这个公开仓库只发布格式说明和共享规则。

## 导出和合并

- **Windows**　使用 `logs export --dir <私有目录> --days 7` 导出，用 `logs merge --dir <私有目录> --days 7` 合并。命令由 `PersonalTunnel.Cli.exe` 执行。省略 `--days` 时默认 7 天，允许指定 1 至 14 天。
- **Android**　在「工具 → 多机日志摘要」点「导出摘要」，用系统文件选择器保存最近 7 天的摘要。点「合并摘要」可选择多份文件，在手机上查看合并统计。
- **同一设备多次导出**　保留系统生成的 `route-summary-<machineId>.json` 文件名，将较新的文件替换到私有审核目录。Windows 根据文件名与文件内标识核对归属。Android 按文件内标识汇聚同一设备的摘要。

客户端导出当前窗口内的 ikerRule 记录，按 UTC 日期统计。合并按目标、规则类型、分流动作和结果分组，统计样本数、参与设备数和有记录的日期数。样本是客户端记录的观测，应用的全部请求次数可能更多。

## 字段

| 字段 | 类型与取值 |
| --- | --- |
| `version` | 整数 `1` |
| `machineId` | 本机随机生成的 32 位小写十六进制标识 |
| `rows` | 摘要行数组。每份文件中相同的日期、目标、规则类型、分流动作和结果最多出现一次 |
| `rows[].day` | UTC 日期，格式 `YYYY-MM-DD` |
| `rows[].target` | 通过客户端过滤的公开形态域名或公网 IP |
| `rows[].rule` | 规则类型，如 `GEOSITE`、`DOMAINSUFFIX`、`GEOIP` 或 `MATCH` |
| `rows[].route` | `DIRECT`、`PROXY` 或 `REJECT` |
| `rows[].outcome` | `connected` 或 `failed` |
| `rows[].samples` | 1 至 1,000,000 的整数 |

文件使用 UTF-8 JSON，单份摘要上限 16 MiB 和 40,000 行。客户端会排除明显的内网、特用地址和保留测试名称。公开形态的目标仍可能揭示设备的访问活动。

下面只演示字段。日期、设备标识和样本为合成值，域名使用 RFC 2606 的保留示例。客户端会过滤该域名。

```json
{
  "version": 1,
  "machineId": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "rows": [
    {
      "day": "2000-01-01",
      "target": "example.com",
      "rule": "DOMAINSUFFIX",
      "route": "DIRECT",
      "outcome": "connected",
      "samples": 3
    }
  ]
}
```

审核人从摘要中确认适用于多设备的分流改动，通过校验后只更新 [共享规则](../rules/ikerRule.yaml)。原始日志与摘要留在私有审核目录。
