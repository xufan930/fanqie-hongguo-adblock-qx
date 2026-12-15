# 番茄小说 & 红果短剧去广告（Quantumult X）

由 Surge 模块 [FanQie-HongGuo-AdBlock.sgmodule](https://github.com/liidolidol/fanqie-hongguo-adblock) 转换而来。

## 文件

| 文件 | 用途 |
|------|------|
| `FanQie-HongGuo-AdBlock.list` | 过滤规则（filter） |
| `FanQie-HongGuo-AdBlock.conf` | 重写 + MITM hostname |

## 安装（Quantumult X）

### 远程直链

过滤规则：
```
https://raw.githubusercontent.com/xufan930/fanqie-hongguo-adblock-qx/main/FanQie-HongGuo-AdBlock.list
```

重写：
```
https://raw.githubusercontent.com/xufan930/fanqie-hongguo-adblock-qx/main/FanQie-HongGuo-AdBlock.conf
```

### 1. 过滤规则

配置 → 过滤规则 → 引用 → 添加上面的过滤规则链接。

**注意：** 不要勾选 `force-policy`，否则文件里的 `direct` 放行规则会失效。

### 2. 重写

配置 → 重写 → 引用 → 添加上面的重写链接。  
并确保已启用 **MITM**（安装并信任证书）。

### 3. 生效

强退番茄小说 / 红果短剧后重新打开。

## 转换说明

| Surge | Quantumult X |
|-------|----------------|
| `DOMAIN` | `HOST` |
| `DOMAIN-SUFFIX` | `HOST-SUFFIX` |
| `DOMAIN-KEYWORD` | `HOST-KEYWORD` |
| `REJECT` | `reject` |
| `REJECT-TINYGIF` | `reject-img` |
| `REJECT-DROP` | `reject` |
| `DIRECT` | `direct` |
| URL Rewrite `- reject-*` | `url reject-*` |
| `DEST-PORT,53,REJECT` | 已省略（QX 过滤规则不支持，且会破坏 DNS） |

## 风险提示

原模块含较宽规则（如 `HOST-KEYWORD,ads`、大段 `IP-CIDR`），可能误伤其他 App。若异常，可先只启用重写文件，或注释掉过宽的过滤行。
