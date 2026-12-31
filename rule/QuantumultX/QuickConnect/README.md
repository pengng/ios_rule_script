# 🧸 QuickConnect

## 规则说明

匹配 quickconnect.cn、quickconnect.to、quickconnect.com 及其所有子域名，覆盖国区和国际区的服务发现、打洞、中继和 WebRTC 节点。保留原有的群晖账户、推送和下载规则。所有命中流量均使用客户端为此规则集指定的策略，直接连接 NAS IP 的流量不在域名规则范围内。

## 规则统计

最后更新日期：2026-12-31

| 类型 | 数量(条) |
| ---- | ---- |
| HOST | 2 |
| HOST-SUFFIX | 4 |
| TOTAL | 6 |

## QuantumultX

使用远程分流规则，默认策略标签为 QuickConnect。

**MASTER 分支**

https://raw.githubusercontent.com/pengng/ios_rule_script/master/rule/QuantumultX/QuickConnect/QuickConnect.list

**MASTER 分支 CDN**

https://cdn.jsdelivr.net/gh/pengng/ios_rule_script@master/rule/QuantumultX/QuickConnect/QuickConnect.list

## 数据来源

- [blackmatrix7 原始规则](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/QuantumultX/QuickConnect)
- [群晖官方服务域名清单](https://kb.synology.com/en-global/DSM/tutorial/What_websites_does_Synology_NAS_connect_to_when_running_services_or_updating_software)

### 感谢

[@fiiir](https://github.com/fiiir) [@Tartarus2014](https://github.com/Tartarus2014) [@zjcfynn](https://github.com/zjcfynn) [@chenyiping1995](https://github.com/chenyiping1995) [@vhdj](https://github.com/vhdj)

提供规则数据源及改进建议。
