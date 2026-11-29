# arachno-spider

个人爬虫项目集合。按「一个垂直领域一个仓库、一个站点一个 spider」组织，彼此独立、可单独运行。

## 维护中

| 仓库 | 垂直 / 目标 | 技术栈 | 说明 |
| --- | --- | --- | --- |
| [zhaopin](https://github.com/arachno-spider/zhaopin) | 招聘（拉勾、腾讯招聘） | Scrapy 2.x | 合并原 `job_search` + `tencent-zhaopin` |
| [book](https://github.com/arachno-spider/book) | 图书（豆瓣） | Scrapy 2.x | 原 `doubanbook` 重命名并升级 |
| [movie](https://github.com/arachno-spider/movie) | 影视（豆瓣 Top250） | Scrapy 2.x | 原 `douban` 重写，图书部分拆到 `book` |
| [dianping](https://github.com/arachno-spider/dianping) | 本地生活（大众点评） | Scrapy 2.x | 原 `dazhong` 重命名并重写 |
| [proxy-pool](https://github.com/arachno-spider/proxy-pool) | 代理 IP 池服务 | FastAPI + httpx + SQLite | 取代原 `ipagency` |
| [crawler-china-mainland-universities](https://github.com/arachno-spider/crawler-china-mainland-universities) | 高校列表（学信网） | Node 20 + cheerio | v3.0.0，站点有瑞数防护，需 `--browser` |
| [UserAgent](https://github.com/arachno-spider/UserAgent) | User-Agent 抓取 | Scrapy | — |

## 归档参考（不再维护）

| 仓库 | 目标 | 技术栈 | 说明 |
| --- | --- | --- | --- |
| [jd_spider](https://github.com/arachno-spider/jd_spider) | 京东商品 / 评论 | Scrapy 1.4 + scrapy-redis + MongoDB | 2019 停更 |
| [UGC-profile-identify](https://github.com/arachno-spider/UGC-profile-identify) | Twitter / YouTube / Facebook | Scrapy 1.4 | 2016，研究性质 |
| [spider-Scrapy](https://github.com/arachno-spider/spider-Scrapy) | Scrapy 练习合集 | Scrapy 1.4 + MySQL | 已归档并拆分为独立仓库 |
| [ipagency](https://github.com/arachno-spider/ipagency) | 代理 IP 池（旧实现） | Scrapy 1.4 + MongoDB | 已归档，由 `proxy-pool` 取代 |
| [doubantest](https://github.com/arachno-spider/doubantest) | 第一个豆瓣爬虫 demo | Scrapy 1.4 | 待删除 |

## 更名 / 合并记录

| 旧名 | 去向 |
| --- | --- |
| `job_search` | 拉勾 / 腾讯招聘 spider 合并进 [zhaopin](https://github.com/arachno-spider/zhaopin)（已归档） |
| `tencent-zhaopin` | 合并进 [zhaopin](https://github.com/arachno-spider/zhaopin) 的 `tencent` spider（已归档） |
| `doubanbook` | 重命名为 [book](https://github.com/arachno-spider/book) |
| `douban` | 重命名为 [movie](https://github.com/arachno-spider/movie) |
| `dazhong` | 重命名为 [dianping](https://github.com/arachno-spider/dianping) |

## 约定

- 一个垂直领域一个仓库，一个站点一个 spider；解析逻辑放 `parsers.py` 纯函数，便于单测。
- 新项目：Python 3.11+ / Node 20+，Scrapy 2.x，JSONL 或 SQLite 输出，默认不依赖外部数据库。
- 不提交 `.DS_Store`、`.idea/`、`.ropeproject/`、`*.swp`、日志与抓取结果。
- 数据库密码、Cookie、代理凭据一律走环境变量。
- 归档仓库只读；恢复维护前先 `unarchive` 并升级依赖。
