# libretv-sources

[LibreTV](https://github.com/LibreTV-Team/LibreTV) 自用点播源列表,见 `libretv-sources.json`(共 15 个源)。

## Raw 地址

```
https://raw.githubusercontent.com/f-ishelly/libretv-sources/main/libretv-sources.json
```

## 代理说明

LibreTV 部署在飞牛 NAS 上,NAS 本身不走代理。2026-12-05 在 NAS 直连(联通出口)下测试各源列表接口,部分源无法访问或很不稳定,需要通过 OpenClash 走代理。

| 分类 | 源 | 直连表现 |
| --- | --- | --- |
| 无需代理 | 360资源、猫眼资源 | 稳定,响应小于 1 秒 |
| 必须代理 | 爱奇艺资源、光速资源、非凡资源、量子资源、暴风资源、如意资源 | 连续 3 次超时,如意资源连接被重置 |
| 建议代理 | 无尽资源、虎牙资源、红牛资源、金鹰资源、金鹰资源2、极速资源、U酷资源 | 能通,但 5 次请求耗时在 1 到 20 秒之间波动,偶发超时 |

这次只测了列表接口。视频切片(m3u8/ts)所在的域名不一定与接口相同,播放卡顿时需要另外抓取域名补充规则。

## OpenClash 规则

策略组按 `Proxy` 编写,请改成你自己的策略组名。

### 必须代理

```yaml
- DOMAIN-SUFFIX,iqiyizyapi.com,Proxy
- DOMAIN-SUFFIX,guangsuapi.com,Proxy
- DOMAIN-SUFFIX,ffzyapi.com,Proxy
- DOMAIN-SUFFIX,lziapi.com,Proxy
- DOMAIN-SUFFIX,bfzyapi.com,Proxy
- DOMAIN-SUFFIX,rycjapi.com,Proxy
```

### 建议代理(直连不稳定,可选)

```yaml
- DOMAIN-SUFFIX,wujinapi.com,Proxy
- DOMAIN-SUFFIX,huyaapi.com,Proxy
- DOMAIN-SUFFIX,hongniuzy2.com,Proxy
- DOMAIN-SUFFIX,jyzyapi.com,Proxy
- DOMAIN-SUFFIX,jinyingzy.com,Proxy
- DOMAIN-SUFFIX,jszyapi.com,Proxy
- DOMAIN-SUFFIX,ukuapi88.com,Proxy
```

规则加在自定义规则文件 `rules:` 段的最前面,保存后重启 OpenClash 生效。
