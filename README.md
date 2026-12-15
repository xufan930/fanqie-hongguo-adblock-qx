# 番茄小说 & 红果短剧去广告（Quantumult X）

由 Surge 模块 [FanQie-HongGuo-AdBlock.sgmodule](https://github.com/liidolidol/fanqie-hongguo-adblock) 转换而来。

## 安装

### 1. 分流（过滤规则）直链

```
https://raw.githubusercontent.com/xufan930/fanqie-hongguo-adblock-qx/main/FanQie-HongGuo-AdBlock.list
```

Quantumult X → 配置 → **过滤规则**（分流）→ 引用 → 粘贴上面链接。

**注意：** 不要勾选 `force-policy`，否则文件里的 `direct` 放行规则会失效。

### 2. 重写直链

```
https://raw.githubusercontent.com/xufan930/fanqie-hongguo-adblock-qx/main/FanQie-HongGuo-AdBlock.conf
```

Quantumult X → 配置 → **重写** → 引用 → 粘贴上面链接。  
并确保已启用 **MITM**（安装并信任证书）。hostname 会随重写资源自动加载。

### 3. 生效

强退番茄小说 / 红果短剧，重新打开。

## 文件

- `FanQie-HongGuo-AdBlock.list` — 分流 / 过滤规则（reject 广告域名等）
- `FanQie-HongGuo-AdBlock.conf` — 重写 + MITM hostname

## 说明

QX 里菜单名是「过滤规则」，作用就是分流：把匹配到的请求指到 `reject` / `direct` 等策略。  
「重写」是另一套（URL 拦截 + MITM），两个都建议加上。

## 风险提示

原模块含较宽规则（如 `HOST-KEYWORD,ads`、大段 `IP-CIDR`），可能误伤其他 App。若异常，可先只启用重写文件。
