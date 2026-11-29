# arachno-spider

个人爬虫项目集合。按「一个爬虫一个仓库」组织，彼此独立、可单独运行；
历史项目原样保留作为参考，新爬虫按现代 Scrapy 规范重写。

## 仓库索引

| 仓库 | 目标 | 技术栈 | 状态 |
| --- | --- | --- | --- |
| [UserAgent](https://github.com/arachno-spider/UserAgent) | User-Agent 抓取 | Scrapy | 维护中 |
| [proxy-pool](https://github.com/arachno-spider/proxy-pool) | 代理 IP 池服务（抓取/校验/评分/API） | FastAPI + httpx + SQLite | 维护中 |
| [crawler-china-mainland-universities](https://github.com/arachno-spider/crawler-china-mainland-universities) | 学信网 · 中国大陆高校列表（JSON） | Node 20 + cheerio | 可用（v3.0.0，站点有瑞数防护，需 `--browser`） |
| [jd_spider](https://github.com/arachno-spider/jd_spider) | 京东商品 / 评论（分布式） | Scrapy + scrapy-redis + MongoDB | 归档参考（2019 停更） |
| [job_search](https://github.com/arachno-spider/job_search) | 拉勾 / 腾讯招聘采集 + 就业搜索 demo | Scrapy + scrapy-redis + MongoDB | 归档参考 |
| [ipagency](https://github.com/arachno-spider/ipagency) | 代理 IP 池（旧实现） | Scrapy + MongoDB | 已由 proxy-pool 取代 |
| [douban](https://github.com/arachno-spider/douban) | 豆瓣电影 / 图书 | Scrapy | 归档参考 |
| [doubanbook](https://github.com/arachno-spider/doubanbook) | 豆瓣图书 Top250 | Scrapy | 归档参考 |
| [doubantest](https://github.com/arachno-spider/doubantest) | 第一个豆瓣爬虫 demo | Scrapy | 归档参考 |
| [dazhong](https://github.com/arachno-spider/dazhong) | 大众点评会员与评论 | Scrapy | 归档参考 |
| [tencent-zhaopin](https://github.com/arachno-spider/tencent-zhaopin) | 腾讯招聘 | Scrapy | 归档参考 |
| [UGC-profile-identify](https://github.com/arachno-spider/UGC-profile-identify) | Twitter / YouTube / Facebook 采集 | Scrapy | 归档参考（2016） |
| [spider-Scrapy](https://github.com/arachno-spider/spider-Scrapy) | Scrapy 练习合集（**已归档**） | Scrapy 1.4 + MySQL | 已拆分为上面的独立仓库 |

## 约定

- 一个爬虫一个仓库，各自带 `scrapy.cfg` / `settings.py`，不共享配置。
- 新项目：Python 3.11+、Scrapy 2.x；旧代码（Scrapy 1.4 / Python 2 语法）仅作参考。
- 不提交 `.DS_Store`、`.idea/`、`.ropeproject/`、`*.swp`、日志与抓取结果。
- 数据库密码、Cookie、代理凭据一律走环境变量，不写进 `pipelines.py` / `settings.py`。
- 归档仓库只读；如要恢复维护，先 `unarchive` 再升级依赖。

## 状态说明

「归档参考」表示代码结构可借鉴，但目标站点已改版、依赖版本过旧，直接运行大概率失败；
重跑前需要升级 Scrapy、改写 Python 2 语法并重新适配页面。
