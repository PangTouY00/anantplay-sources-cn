# AnantPlay 片源筛选结果（中国）

这份列表是从一台中国大陆的设备实测出来的，不是抄来的评分。电视（小米 S85）走的也是这台手机
的热点，所以这里的测量就是那台电视的实际网络条件。

生成时间：2026-12-02。上游数据：`AnantPlay/scraper` 的 sites.json、events.json，
`AnantPlay/sources` 的 deeplinks.json。

## 判据

| 文件 | 保留条件 |
| --- | --- |
| `sites-ok.json` | 该站点的地址用普通浏览器请求能返回 200 且页面在 8 秒内到达。主地址不通、但它的镜像地址通的，改成用那个镜像（27 处）。分类列表和 29 个语言分组里的地址都单独测过（语言分组里有 527 个地址只出现在分组里，不在分类列表里）。 |
| `sites-dead.json` | 上面这条不通的：DNS 解析失败、连接超时、或稳定返回 403/404。两轮不同请求头都试过，结果一致。 |
| `events-ok.json` | 每场赛事只保留它列出的、这台网络能连上的直播站点；所有站点都连不上的赛事整条去掉。 |
| `deeplinks-ok.json` | 只保留实测能打开的站点。 |

## 结果（2026-12-02 这次）

分类列表 699 条里保留 561 条、去掉 138 条；语言分组 491 条里保留 346 条、去掉 145 条。
赛事 238 场保留 218 场（另外 20 场列出的直播站点这台网络全都连不上）。片名直达链接 149 个站点保留 118 个。
被去掉的主要是：被墙的境外大站（YouTube、Internet Archive、VK、Dailymotion、BBC iPlayer、ARTE、Rumble、odysee、reddit）、
一批稳定返回 403 的小站、和已经停掉或域名失效的站。

## 已知边界

- 测的是「打开站点」这一段。站点后面的视频托管在第三方播放器上，各家不同，没有逐站验证到流。
- 只测了一次。这类站点换域名频繁，隔几周应当重测一遍。
- 上游列表本身每 12 小时会更新，这份快照不会跟着变。

## 重新生成

```sh
python3 tools/sitecheck.py sites.json sites_probe.tsv --workers 25 --timeout 15 --bodies bodies
python3 tools/recheck.py sites_probe.tsv sites_probe2.tsv --workers 20 --timeout 15
python3 tools/hostprobe.py host_urls.txt host_probe.tsv --workers 25 --timeout 12
python3 tools/filter_sources.py --sites sites.json \
  --probe sites_probe.tsv --probe sites_probe2.tsv --probe host_probe.tsv \
  --events events.json --deeplinks deeplinks.json --outdir filtered
```
脚本在生成它的那台设备上：/storage/emulated/0/Work/tools/。
