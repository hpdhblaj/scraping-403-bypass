# Web Scraping 403 Error 完整排查指南：为什么你的爬虫一直被拒？怎么根治？遇到 Cloudflare、Akamai、DataDome 分别怎么办？（附各方案成本对比）

你写好了爬虫，目标页面在浏览器里打开完全正常，但脚本一跑起来就是 `403 Forbidden`。

不是 404，页面存在。不是 500，服务器没崩。就是 403——服务器看到了你的请求，然后直接拒掉了。

这种感觉挺挫败的。更烦人的是，换个 User-Agent 可能管一会儿，加上 proxy 又管一会儿，然后又 403 了。不停地打补丁，却越补越漏。

这篇文章想帮你把这件事彻底搞清楚：403 到底是怎么触发的，不同来源的 403 有什么区别，手动修法能做到哪一步，以及什么时候用 API 方案才是更省力的选择。

---

## 什么是 web scraping 403 error？为什么它跟普通 403 不一样

先说清楚定义。**HTTP 403 Forbidden** 的意思是：服务器理解你的请求，但拒绝执行它。

普通用户碰到 403，通常是权限不够——比如访问了需要登录的页面。但在 web scraping 场景里，403 的含义完全不同：**目标页面对普通用户是公开的，但反爬系统把你的请求识别为自动化流量，然后拒掉了**。

这两种 403 的根本区别在于：普通 403 是你没资格看，爬虫 403 是你"看上去不像人"。

处理方式自然也完全不同。前者要解决认证，后者要解决伪装。

---

## Web scraping 403 error 的五个触发来源

403 不是一个原因造成的。我把常见触发来源归成五类，知道是哪类才能对症下药。

### 1. User-Agent 暴露了你是爬虫

Python `requests` 库默认发的 User-Agent 长这样：`python-requests/2.28.1`。服务器扫一眼就知道不是真人。

改成 Chrome 的 UA 是最基础的修法，但光改这一个往往不够用——下面还有更深的检测层。

### 2. HTTP 请求头不完整

真实浏览器发请求时会带一大堆 header：`Accept`、`Accept-Language`、`Accept-Encoding`、`Sec-Ch-Ua`、`Sec-Fetch-Site` 等等。用 `requests` 裸发的请求头极其简单，反爬系统见过太多这种模式，直接过滤掉。

### 3. IP 声誉差或请求频率过高

数据中心 IP（比如 AWS、GCP 的服务器地址）在很多反爬数据库里有记录，请求一发出去就被标记了。另外，同一个 IP 短时间内请求几百次，哪怕 UA 完全正常，也会触发频率限制然后 403。

### 4. TLS 指纹被识别

这个是很多人不知道的检测层。每种 HTTP 客户端在建立 TLS 连接时会产生独特的"握手指纹"（JA3/JA4 hash）。Python `requests` 的 TLS 指纹跟 Chrome 的完全不同，哪怕你把 UA 和 header 都伪装得一模一样，这一层仍然会把你出卖。Cloudflare、Akamai 都在用这个检测。

### 5. JavaScript 挑战无法执行

有些页面在响应前会先跑一段 JS——生成 token、验证浏览器环境、检查 canvas 指纹。普通 HTTP 客户端根本不执行 JS，拿不到 token，服务器就直接返回 403。

---

## 先判断你的 403 是哪种，再决定怎么修

处理 web scraping 403 error 的时候，很多人上来就换 proxy，但其实第一步应该是**读错误页面的内容**。不同来源的 403 页面长相完全不一样：

- **Cloudflare**：页面里会有 Cloudflare 的字样，错误码一般是 1010、1012、1020
- **Akamai**：页面会有一串 Reference Number，格式类似 `#18.XXXXXXXX`
- **DataDome**：页面通常显示一个 CAPTCHA 挑战或者直接跳到一个 datadome 相关的 URL
- **普通速率限制**：响应头里可能有 `Retry-After`，错误码有时候是 429 而不是 403
- **纯 header 不足**：页面可能只是返回空内容或者一个简单的"access denied"

明确了来源，修的方向就清楚多了。

---

## 手动修法：从简单到复杂，按这个顺序试

下面是处理 web scraping 403 error 的标准升级路径。**先从最简单的试，确认无效再往下一级走**。

### 第一步：补齐 HTTP headers

把 header 尽量模拟真实 Chrome：

python
headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36",
    "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8",
    "Accept-Language": "en-US,en;q=0.5",
    "Accept-Encoding": "gzip, deflate, br",
    "Connection": "keep-alive",
    "Upgrade-Insecure-Requests": "1",
    "Sec-Fetch-Dest": "document",
    "Sec-Fetch-Mode": "navigate",
    "Sec-Fetch-Site": "none",
}


适用场景：没有反爬系统、或者反爬系统比较基础的网站。对 Cloudflare 基本没用。

### 第二步：加请求间隔 + 随机延迟

python
import time
import random

time.sleep(random.uniform(1.5, 4.0))


高频请求触发的 403，加延迟经常能解。随机化间隔比固定间隔好，固定间隔本身也是一种可识别的机器特征。

### 第三步：加 proxy 轮换

找一批 proxy，每次请求换一个 IP。住宅 IP（Residential proxy）比数据中心 IP 效果好，因为它们来自真实 ISP，声誉评分高。

但要注意：自己维护一个 proxy 池成本不低——需要持续测速、剔除死 proxy、应对目标网站的 proxy 检测。如果规模小，临时凑合；规模大了，这块维护成本本身就能吃掉不少精力。

### 第四步：换成 curl_cffi 处理 TLS 指纹

针对 TLS 指纹检测，Python `requests` 是解决不了的。`curl_cffi` 这个库可以模拟特定浏览器的 TLS 握手：

python
from curl_cffi import requests

response = requests.get(
    "https://target-site.com",
    impersonate="chrome124"
)


适用场景：页面在浏览器里能打开，但 requests + proxy 还是 403，大概率是 TLS 指纹问题。

### 第五步：用 Playwright 或 Selenium 跑真实浏览器

JS 挑战绕不过去的时候，只能开真浏览器。Playwright 相对轻量，支持异步，比 Selenium 好维护一些。

但这一层的问题是：真浏览器慢，并发跑起来资源消耗大，而且 Cloudflare 现在对 headless 浏览器也有检测（canvas 指纹、WebGL 指纹等）。打补丁是没头的。

---

## 手动修法的上限在哪里

说实话，以上这些方法在小规模、目标网站防护一般的情况下都能用。但有几种场景，手动修基本是徒劳的：

- **Cloudflare 开了 Bot Fight Mode 或 Super Bot Fight Mode**：光凭 headers 和 proxy 根本过不去
- **Akamai Bot Manager**：IP 声誉、请求行为、浏览器指纹三层同时检测，缺一不可
- **DataDome**：行为分析非常精细，会检测鼠标移动轨迹、键盘节奏、页面停留时间这类行为特征
- **PerimeterX（现在叫 HUMAN）**：会注入 JS 收集客户端信号，然后生成签名 token，普通 HTTP 客户端完全无法复现

这些反爬系统的共同点是：它们不只看一两个信号，而是同时分析几十个维度，只要有一项对不上，就是 403。手动维护这套绕过逻辑，既耗时又容易随着系统更新失效。

---

## 用 ScraperAPI 处理 web scraping 403 error

[ScraperAPI](https://www.scraperapi.com/?fp_ref=coupons) 做的事情就一件：把你的 scraping 请求变成看起来完全像真人浏览器发出的请求，然后把干净的 HTML 还给你。

用法很简单，不用改你现有的 scraping 逻辑：

python
import requests

payload = {
    "api_key": "YOUR_API_KEY",
    "url": "https://target-site.com/page",
    "render": "true"  # 需要 JS 渲染时加这个
}

response = requests.get(
    "http://api.scraperapi.com",
    params=payload
)

print(response.text)


一行代码换个 endpoint，其他照旧。

它在后面做的事情包括：

- **自动轮换 40M+ 住宅和移动 IP**：请求来自真实 ISP（Comcast、Verizon 这类），不是数据中心地址
- **TLS 指纹匹配**：模拟真实 Chrome 的握手，JA3 hash 对得上
- **JS 渲染**：开启 `render=true` 后走真实浏览器环境，JS 挑战可以执行
- **Session 保持**：跨页面的 cookie 和 token 自动维护，登录态不会丢
- **自动重试**：遇到 403 或其他错误会自动换 IP 重试，不用你写 retry 逻辑

对 Cloudflare、Akamai、PerimeterX 这些强反爬系统，ScraperAPI 有专门的 bypass 模式——**Ultra Premium**，打开后走的是特殊处理链路，成功率明显高于普通请求。

👉 [查看 ScraperAPI 当前所有套餐与定价](https://www.scraperapi.com/?fp_ref=coupons)

---

## ScraperAPI 套餐对比（全部套餐）

先说免费试用：注册后不用信用卡，直接拿 5,000 个 API Credits，7 天内可以测，不爽 7 天内可以全额退。

| 套餐 | 月付价格 | 年付价格（省10%）| API Credits | 并发线程 | 地理定向 | 付购买链接 |
|------|---------|----------------|-------------|---------|---------|---------|
| **Hobby** | $49/月 | $44.10/月 | 100,000 | 20 | 美国 & 欧盟 |  [选择 Hobby](https://www.scraperapi.com/?fp_ref=coupons) |
| **Startup** | $149/月 | $134.10/月 | 1,000,000 | 50 | 美国 & 欧盟 |  [选择 Startup](https://www.scraperapi.com/?fp_ref=coupons) |
| **Business** | $299/月 | $269.10/月 | 3,000,000 | 100 | 全球（国家级） |  [选择 Business](https://www.scraperapi.com/?fp_ref=coupons) |
| **Scaling** | $475/月 | $427.50/月 | 5,000,000 | 200 | 全球（国家级） |  [选择 Scaling](https://www.scraperapi.com/?fp_ref=coupons) |
| **Professional** | $975/月 | $877.50/月 | 10,500,000 | 300 | 全球（国家级） |  [选择 Professional](https://www.scraperapi.com/?fp_ref=coupons) |
| **Advanced** | $1,975/月 | $1,777.50/月 | 21,500,000 | 500 | 全球（国家级） |  [选择 Advanced](https://www.scraperapi.com/?fp_ref=coupons) |
| **Enterprise** | 定制 | 定制 | 22M+ | 500+ | 全球 |  [联系销售团队](https://www.scraperapi.com/contact-sales/?fp_ref=coupons) |

所有套餐都包含：JS 渲染、Premium 代理、JSON 自动解析、自动轮换、CAPTCHA 处理、99.9% 在线率保证、无限带宽。

Business 及以上套餐的分析历史没有时间限制，Scaling 及以上支持超量按需付费（PAYG），不会因为跑完 credits 直接停掉。

---

## 什么时候该用 ScraperAPI，什么时候自己搞够用了

这个问题讲真没有统一答案，取决于你的规模和目标站点。我自己的判断标准大概是这样：

**自己处理合适的情况：**
- 每天请求量在几千以内
- 目标网站没有上 Cloudflare 或类似反爬系统
- 开发时间充裕，愿意持续维护 bypass 逻辑

**用 ScraperAPI 更合适的情况：**
- 目标是 Cloudflare / Akamai / DataDome 保护的网站，手动修了好几次还是 403
- 每天要跑几万甚至几十万个请求
- 不想花时间维护 proxy 池和 TLS 绕过逻辑，让工程师专注在数据用途上
- 需要覆盖多个国家的 IP 做地理定向抓取

算一笔账：Startup 套餐 $149/月，100 万次请求，每次请求成本大约 $0.000149。自己搭一套住宅 proxy + 维护成本，加上工程师时间，很多情况下是更贵的。

---

## FAQ

**Q：我每次请求都 403，但浏览器里打开完全正常，是什么原因？**

A：最常见的两个原因：一是 TLS 指纹被识别（Python requests 的指纹跟浏览器不一样），二是网站需要 JS 执行才能返回内容。前者换 `curl_cffi` 或走 API，后者用带 JS 渲染的方案。

**Q：换了住宅 proxy 之后还是 403，为什么？**

A：住宅 proxy 能解决 IP 声誉问题，但如果网站同时在检测 TLS 指纹、请求头完整性或 JS 挑战，光换 IP 没用。这几层需要同时处理。

**Q：ScraperAPI 的 Ultra Premium 模式是什么，什么时候需要开？**

A：Ultra Premium 是专门针对强反爬系统（Cloudflare、Akamai、PerimeterX 等）的绕过链路。对普通网站，普通模式就够；如果碰到这些系统保护的页面还是 403，开 Ultra Premium。不过 Ultra Premium 消耗的 credits 比普通请求多，成本会高一些。

**Q：ScraperAPI 支持哪些编程语言？**

A：Python、Node.js、PHP、Ruby、Java、cURL 都有示例，本质上是一个 HTTP endpoint，任何能发 HTTP 请求的语言都能用。

**Q：试用期结束后觉得不合适，能退款吗？**

A：付费后 7 天内不满意可以全额退，不需要给理由，联系 support 就处理。

---

## 最后

Web scraping 遇到 403 error，根本原因基本上就这么几种：UA 太裸、header 不全、IP 被标记、TLS 指纹不匹配、JS 挑战跑不起来。每一层都有对应的修法，按顺序升级试就行。

对大多数轻量项目，补好 header + 加个 proxy 轮换基本能搞定。目标网站上了 Cloudflare 或者 Akamai 这类系统，手动维护的回报率开始变低，ScraperAPI 这类 API 方案就值得考虑了。

不用每次都从头打一场 403 阻击战。

👉 [免费试用 ScraperAPI，5,000 次请求，不需要信用卡](https://www.scraperapi.com/?fp_ref=coupons)
