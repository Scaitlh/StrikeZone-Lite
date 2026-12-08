# StrikeZone Lite

极简行情工作台。**一个 `index.html`，零依赖、零后端、零构建。**

## 用

- 本机：双击 `index.html` 即可（需要联网取行情）。
- 在线：https://scaitlh.github.io/StrikeZone-Lite/
- 发给别人：页面里点「复制分享链接」，网址自带自选列表，对方打开就看到同一组股票。

## 为什么不卡

| 完整版 StrikeZone | StrikeZone Lite |
| --- | --- |
| 729 个文件、Python venv、372 个 npm 包 | 1 个 HTML 文件 |
| 前后端两个常驻服务 | 无需启动任何服务 |
| 多接口并发 + 定时轮询 | **一个接口、一次请求、点一次取一次** |
| 需要安装部署 | 双击即用 / 静态托管即用 |

功能只保留：自选股列表、批量报价、涨跌幅、点击展开详情、代码联想、链接分享。
砍掉：自动刷新、K 线、研报、AI 编排、多数据源、后台取数。

## 支持

A 股（沪深京）、指数、港股、美股。输入 `600519`、`hk00700`、`AAPL` 均可自动识别。
涨红跌绿（A 股习惯）。自选列表存浏览器 localStorage，不上传。

## 数据

腾讯财经公开行情接口（`<script charset="GBK">` 加载，无需代理、无需 key）。
非交易时段显示最近收盘价。**行情有延迟，仅供参考，不构成投资建议。**

基于 [Vibe-Research](https://github.com/simonlin1212/Vibe-Research) 完整版精简而来，MIT 许可。
