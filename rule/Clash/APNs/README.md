# 🧸 APNs

## 规则说明

用于 Apple 推送通知服务分流。push.apple.com 后缀匹配推送主机，identity.apple.com 用于证书申请。保留 Apple 公布的 5 个 IPv4 和 4 个 IPv6 网段，使用 no-resolve 避免仅为匹配 IP 而查询 DNS。

为兼容原配置，保留 akadns.net 后缀和 apple.com.edgekey.net 关键词。两条规则可能匹配其他服务。网段也可能由其他服务共用。

## 规则统计

最后更新时间：2026-12-27 01:05:36

| 类型 | 数量(条) |
| ---- | ---- |
| DOMAIN | 1 |
| DOMAIN-SUFFIX | 2 |
| DOMAIN-KEYWORD | 1 |
| IP-CIDR | 5 |
| IP-CIDR6 | 4 |
| TOTAL | 13 |

## Clash

#### 使用说明

- APNs.yaml，请使用 behavior: "classical"。
- 请将本规则集放在通用 Apple 规则之前。

#### 规则链接

**MASTER分支**

https://raw.githubusercontent.com/pengng/ios_rule_script/master/rule/Clash/APNs/APNs.yaml

**MASTER分支 CDN**

https://cdn.jsdelivr.net/gh/pengng/ios_rule_script@master/rule/Clash/APNs/APNs.yaml

## 数据来源

- [Apple 推送通知网络要求](https://support.apple.com/zh-cn/102266)
- [Apple 企业网络主机和端口](https://support.apple.com/zh-cn/101555)
- [QuixoticHeart/rule-set](https://github.com/QuixoticHeart/rule-set/blob/ruleset/shadowrocket/apns.list)
