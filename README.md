# 云端系列 · 客户端广告配置

- `ads.json`：钭音助手 / 红薯助手主界面广告位的远程配置。改这个文件即可换广告，软件下次启动生效（客户端拉取走 jsDelivr CDN：https://cdn.jsdelivr.net/gh/lunhui6688-dotcom/yunduan-ads@main/ads.json ）。
- `agent.html`：代理政策说明页（广告点进去的落地页）。
- `products.html`：自家产品互推页。

ads.json 字段：text 文字（必填，最长 120 字）、image 图片直链（可空）、link 点击跳转（可空）、kind 类型（notice 公告 / house 自家互推 / third 第三方）、audience 人群（all 全部 / unpaid 只给未付费 / paid 只给已付费）、enabled 开关。
规则：已付费用户只看 notice + house；未付费全看（audience=paid 的除外）。只许文字/图片/链接，不许放脚本。
