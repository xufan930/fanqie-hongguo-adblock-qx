# 番茄小说 & 红果短剧去广告（Quantumult X）

由 Surge 模块 [FanQie-HongGuo-AdBlock.sgmodule](https://github.com/liidolidol/fanqie-hongguo-adblock) 转换而来。

## 安装

在 QX 的「分流」「重写」页面右上角分别新建引用，粘贴下面的地址即可。

### 1. 分流

```
https://raw.githubusercontent.com/xufan930/fanqie-hongguo-adblock-qx/main/FanQie-HongGuo-AdBlock.list
```

**注意：** 不要勾选 `force-policy`，否则文件里的 `direct` 放行规则会失效。

### 2. 重写

```
https://raw.githubusercontent.com/xufan930/fanqie-hongguo-adblock-qx/main/FanQie-HongGuo-AdBlock.conf
```

并确保已启用 **MITM**（安装并信任证书）。hostname 会随重写资源自动加载。

### 3. 生效

强退番茄小说 / 红果短剧，重新打开。

## 文件

- `FanQie-HongGuo-AdBlock.list` — 分流（reject 广告域名等）
- `FanQie-HongGuo-AdBlock.conf` — 重写 + MITM hostname

## 风险提示

原模块含较宽规则（如 `HOST-KEYWORD,ads`、大段 `IP-CIDR`），可能误伤其他 App。若异常，可先只启用重写。
