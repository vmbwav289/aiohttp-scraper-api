# aiohttp scraper api 实战避坑：我用 ScraperAPI 解决了哪些让人抓狂的问题

用 aiohttp 写爬虫的人，大概都经历过这个阶段——代码跑得飞快，然后 403 一片，IP 被封，Cloudflare 拦截，代理池维护到崩溃。我在这条路上走了挺久，直到换成 ScraperAPI 才算真正省心。

这篇文章不是官网翻译，是我实际用下来的感受，顺带把套餐、价格、怎么跟 aiohttp 配合这些问题一起说清楚。

---

## 为什么 aiohttp + 普通代理越来越难用

aiohttp 本身没问题，异步并发、连接池、session 复用，这些都很好。问题出在目标网站上。

现在稍微有点体量的网站，反爬策略已经不是简单的 User-Agent 检测了。Cloudflare、DataDome、PerimeterX，这些东西会看你的 TLS 指纹、请求头顺序、JavaScript 执行能力。你用 aiohttp 直接打，哪怕换了代理，照样被识别。

我之前维护过一个代理池，大概 200 个住宅 IP，每天要花将近一个小时处理失效 IP、补充新的、调整轮换策略。并发一高，封禁速度比补充速度还快。

ScraperAPI 解决的核心问题就是这个——它不只是代理，它在背后帮你处理 IP 轮换、请求头伪装、浏览器渲染、验证码绕过这一整套。你只需要把目标 URL 传给它的 API 端点，剩下的它来。

---

## aiohttp 接入 ScraperAPI 的实际写法

接入方式有两种，我都用过。

**方式一：代理模式**

把 ScraperAPI 当 HTTP 代理用，aiohttp 的 `proxy` 参数直接传：

```python
import aiohttp
import asyncio

API_KEY = "your_api_key"
PROXY = f"http://scraperapi:{API_KEY}@proxy-server.scraperapi.com:8001"

async def fetch(session, url):
    async with session.get(url, proxy=PROXY, ssl=False) as resp:
        return await resp.text()

async def main():
    urls = ["https://example.com/page1", "https://example.com/page2"]
    async with aiohttp.ClientSession() as session:
        tasks = [fetch(session, url) for url in urls]
        results = await asyncio.gather(*tasks)
    return results

asyncio.run(main())
```

这种方式改动最小，原有代码基本不用动，只是把代理地址换掉。

**方式二：API 端点模式**

直接请求 ScraperAPI 的端点，把目标 URL 作为参数传入：

```python
import aiohttp
import asyncio
from urllib.parse import quote

API_KEY = "your_api_key"
BASE = "https://api.scraperapi.com"

async def fetch(session, url, render_js=False):
    params = {
        "api_key": API_KEY,
        "url": url,
        "render": "true" if render_js else "false
    }
    async with session.get(BASE, params=params) as resp:
        return await resp.text()
```

需要渲染 JavaScript 的页面（比如 React/Vue 写的前端），加上 `render=true` 参数，ScraperAPI 会用无头浏览器帮你跑完再返回 HTML。这个功能用自建方案的话，得自己维护 Playwright 或 Puppeteer 集群，成本不低。

---

## 并发控制：别把并发数打满

用 aiohttp 做异步爬虫，很容易犯的一个错误是并发数设太高。ScraperAPI 的并发限制取决于你的套餐，免费版是 5 个并发，入门付费套餐是 10 个，往上走才更高。

用 `asyncio.Semaphore` 控制并发数，别让请求堆积：

```python
sem = asyncio.Semaphore(10)  # 根据套餐并发数设置

async def fetch_with_limit(session, url):
    async with sem:
        return await fetch(session, url)
```

超出并发限制的请求会返回 429，ScraperAPI 本身会重试，但你这边最好也加上退避逻辑，避免浪费 API 调用额度。

---

## ScraperAPI 套餐完整对比

ScraperAPI 按月付费，以 API 调用次数计费。不同套餐的并发数和功能有差异，选之前要想清楚自己的实际用量。

| 套餐名 | 月调用额度 | 并发数 | JavaScript 渲染 | 价格（月付） | 适合场景 | 购买 |
| ----- | ----------- | ------------- | --- | --- | --- | --- |
| 免费版 | 1,000 次 | 5 | ✓ | $0 | 测试、学习、小型项目验证 | [免费注册试用](https://www.scraperapi.com/?fp_ref=coupons) |
| Hobby | 250,000 次 | 10 | ✓ | $49/月 | 个人项目、中小规模数据采集 | [拿下 Hobby 套餐](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| Startup | 1,000,000 次 | 25 | ✓ | $149/月 | 初创团队、日常业务数据需求 | [拿下 Startup 套餐](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| Business | 3,000,000 次 | 50 | ✓ | $299/月 | 中型业务、高频数据管道 | [拿下 Business 套餐](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| Enterprise | 自定义 | 自定义 | ✓ | 联系报价 | 大规模商业爬取、定制需求 | [联系 Enterprise 方案](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

注：JavaScript 渲染的请求会消耗更多调用额度（通常按 5–10 次普通请求计算），规划用量时要把这个算进去。ScraperAPI 提供 7 天退款保障，付了不满意可以退。

---

## 几个实际用下来觉得有用的功能

**地理位置定向**：加 `country_code=us` 参数，可以指定出口 IP 的国家。做价格监控或者本地化内容抓取的时候很有用，我用这个抓过不同地区的电商定价差异。

**结构化数据提取**：ScraperAPI 有专门针对 Amazon 商品页、Google 搜索结果的结构化提取端点，直接返回 JSON，不用自己写解析逻辑。如果你的目标就是这两类，省了不少事。

**异步批量提交**：有一个 async 端点，可以批量提交 URL，ScraperAPI 在后台处理完回调你的 webhook。适合不需要实时结果、量又很大的场景。

👉 [查看 ScraperAPI 完整功能文档和套餐详情](https://www.scraperapi.com/?fp_ref=coupons)

---

## 常见问题

**ScraperAPI 和 aiohttp 一起用会不会很慢？**

延迟比直连高一些，毕竟请求要经过 ScraperAPI 的节点。普通 HTML 页面通常在 1–3 秒内返回，开了 JS 渲染的会慢到 5–10 秒。如果你的场景对延迟极度敏感，要提前测一下。

**免费版的 1000 次够用吗？**

做功能验证够了，跑一个完整的小项目也勉强够。但如果你要抓几千个页面，还是得升到付费套餐。免费版不需要绑卡，注册就能用。

**JavaScript 渲染会额外扣多少额度？**

官方说明是渲染请求按 5–25 次普通请求计算，具体倍数取决于页面复杂度。实际用下来，大多数页面在 5–10 倍这个范围。建议先用免费版测一下你的目标页面，算清楚再选套餐。

**遇到 429 错误怎么处理？**

两种情况：一是超出并发限制，降低 Semaphore 数量；二是超出月度额度，需要升套餐或等下个月重置。ScraperAPI 的 429 响应里会带说明，看一下 response body 就知道是哪种。

**ScraperAPI 支持 HTTPS 目标站点吗？**

支持。代理模式下记得把 aiohttp 的 `ssl=False` 加上，因为 SSL 验证会在 ScraperAPI 那边处理，你这边不需要再验一遍。

**能抓需要登录的页面吗？**

可以，通过 `session_number` 参数保持会话状态，或者在请求头里带上 Cookie。登录态的维护还是要自己处理，ScraperAPI 不帮你做登录这一步。

**有没有按量计费的选项？**

目前套餐都是按月订阅，没有纯按量付费的选项。如果用量不稳定，可以选低一档套餐，超出额度后升级，下个月再降回来。

---

## 总结

自己维护代理池这条路，我走了大概一年半，最后算了一下时间成本，不划算。ScraperAPI 的定价对于省下来的维护时间来说是合理的，特别是 Hobby 套餐，49 美元一个月，25 万次调用，对大多数个人项目和小团队来说够用。

aiohttp 的异步并发能力 + ScraperAPI 的反检测能力，这个组合目前是我用过最省心的方案。

👉 [现在注册 ScraperAPI，免费额度直接开用，不用绑卡](https://www.scraperapi.com/?fp_ref=coupons)
