# csi300-etf-live

沪深300 ETF 监控站 —— 零依赖单文件公开网页 ×2。

## 页面

| 页面 | 内容 |
|---|---|
| [index.html](./index.html) | 12只沪深300ETF实时溢价率对比（实时估算/收盘确认双口径）、溢价率历史曲线、头部基金规模占流通市值比例 |
| [ratio.html](./ratio.html) | **国家队四只 ETF（510300/510310/510330/159919）合计占沪深300流通市值比例 · 每日历史曲线**，交易所官方份额口径，本地脚本每交易日自动更新 `data/ratio_daily.json` 并推送 |

## 数据

- index.html：浏览器直连腾讯行情/K线、天天基金净值、东方财富指数市值，无服务器。
- ratio.html：`data/ratio_daily.json` 随仓库发布；页面打开时另拉腾讯+东财实时点。
  数据管线在本地 `~/csi300-ratio-monitor`（上交所/深交所官方份额 × 净值 ÷ 流通市值锚点），cron 每交易日 20:37 更新推送。

在线访问：<https://tcbjmaster.github.io/csi300-etf-live/> · [占比监控台](https://tcbjmaster.github.io/csi300-etf-live/ratio.html)
