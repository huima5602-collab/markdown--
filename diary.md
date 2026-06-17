# 日记
## 2026.6.10
### 今日记录
1、编写codex上的初始的一个AI量化模型，但是还是太过于简单，无法用于真实的量化训练
2、codex推荐了几个Github的优质项目阅读了
https://github.com/microsoft/qlib#plans 它是利用一种但是还没有本地部署
https://github.com/freenowill/stock-fish# qlib项目的衍生产品，类似于一个决策架构，引入不同股票大师（例如巴菲特、理查芒格的投资策略）

https://github.com/666ghj/BettaFish 一个舆情分析库，已经通过docker在本地部署,docker本地部署过程可以总结如下：

- 下载zip安装包，解压到本地
- 打开command，通过cd 安装路径的方式进入当前安装包
（前两个步骤也可以直接用Git完成，首先进入一个你要放置克隆库的文件夹，然后运行git clone ...从 GitHub 把项目搬进来）
- 有时需要将作者给的示例配置环节.env.example文件夹改为.env文件夹（自己的真实配置）
- docker compose up -d 通过执行.yaml（.yml这两个后缀一样）配置运行
- docker compose ps 查看系统是否已经启动
- docker compose logs -f bettafish 实时查看 bettafish 这个服务/容器的运行日志，根据具体的服务器去替换
3、更改保存路径的skill的bug修复，创建新项目后任然保存在C盘
### 明日规划
- [ ] 配置[stock-fish](https://github.com/freenowill/stock-fish#)项目
- [ ] 配置[qlib](https://github.com/microsoft/qlib#plans) 项目
- [ ] 配置[V2ray-Collector](https://github.com/MohammadBahemmat/V2ray-Collector)这个节点抓取功能，详细掌握相关的通信协议，以及住宅IP以及中转IP，以及如何搭建自己的节点
- [ ] 解决一下保存路径skill的bug
- [ ] 安装一下serenity的skill
- [ ] 了解一下如何做一个网站，以及如何部署到服务器上
- [ ] 如何线上租用服务器
- [ ] 可以看看Github上的其他量化模型，以及相关文档说明
--------------------------------------------------------------
- [ ] 寻找一下在哪里看中国和美国的加息政策，以及相关国债以及ETF
- [ ] 看一下虚拟币，什么是区块链技术
- [ ] 了解一下1989年日本经济危机，都有哪几次经济危机
- [ ] 继续看b站可转债视频
- [ ] 如何洗钱
- [ ] 吴恩达 机器学习课程

### 图片总结
<figure align="center">
  <img src="https://s41.ax1x.com/2026/06/11/pmK1s1g.png" alt="pmesp59.png" border="0" />
</figure>

<figure align="center">
  <img src="https://s41.ax1x.com/2026/06/11/pmK1ycQ.png" alt="pmesp59.png" border="0" />
</figure>

<figure align="center">
  <img src="https://s41.ax1x.com/2026/06/11/pmK16Xj.png" alt="pmesp59.png" border="0" />
</figure>

## 2026.6.11
### 今日记录
1、配置了[NewsCrawler](https://github.com/NanmiCoder/NewsCrawler)这个是一个通过提交网址来解析它是哪个新闻网站，无意义
2、学会了在Github codespace中运行项目，每个项目会开启一个独立的云环境（Linux系统+vscode）
3、配置[MiroFish](https://github.com/666ghj/MiroFish)项目，这个项目可以推演未来，但是存在一个图谱[zep](https://app.getzep.com/account/billing)的配置,这个太烧钱了。
4、配置[v2finder](https://github.com/pa-ya/v2finder)项目，基于javascript去抓取一些固定网站上的节点，并初步进行测速分类，但是没有实现全网爬取。

### 知识点扩充
- [ ] [爬虫教程](https://nanmicoder.github.io/CrawlerTutorial/%E7%88%AC%E8%99%AB%E8%BF%9B%E4%BB%B7/09_%E6%95%B0%E6%8D%AE%E6%B8%85%E6%B4%97%E4%B8%8E%E9%A2%84%E5%A4%84%E7%90%86.html)B站配有相应教程

### 增加规划
- [ ] 配置[V2ray-Collector](https://github.com/MohammadBahemmat/V2ray-Collector) 这个节点抓取工具
- [ ] 搞懂夏令时、冬令时的关系，以及晨昏线
- [ ] 学习如何搭建自己的网页，独立域名(或者放到一个不会被国家审查到的域名)
- [ ] 如何爬取别人的API蹭被人的token
- [ ] 如何爬取他人的账户信息
- [ ] 黄山路线图以及游玩注意事项
- [ ] 北京游玩图或夏季适合旅游的地方，测骨骺线
- [ ] 宝万之争NotebookLM复盘
- [ ] 阅读Misbehaving
- [ ] 阅读红楼梦

### 图片总结

<figure align="center">
  <img src="https://s41.ax1x.com/2026/06/12/pmKvgMj.png" alt="pmesp59.png" border="0" />
</figure>

<figure align="center">
  <img src="https://s41.ax1x.com/2026/06/12/pmKv2ss.png" alt="pmesp59.png" border="0" />
</figure>

<figure align="center">
  <img src="https://s41.ax1x.com/2026/06/12/pmKjv8g.png" alt="pmesp59.png" border="0" />
  <figcaption>不同模型成本以及缓存率</figcaption>
</figure>

<figure align="center">
  <img src="https://s41.ax1x.com/2026/06/12/pmKjx2Q.png"
  border="0" />
  <figcaption>不同模型的选择</figcaption>
</figure>

## 2026.6.12
### 今日记录
1、配置了一个V2rayN节点测速仓库LiteSpeedTest但是这个仓库有点老，测速结果无法用
2、配置了一个节点抓取仓库[V2ray-Collector](https://github.com/MohammadBahemmat/V2ray-Collector)利用Github Action直接部署到Github上进行定时节点抓取，并且将相关链接加入[v2finder](https://github.com/pa-ya/v2finder)项目中，完善这个项目，同时对于[v2finder](https://github.com/pa-ya/v2finder)这个项目通过增加每次测量的节点数目，提高检测速度
3、在ChatGPT中接入了应用，并把他们的相关功能总结成图片：

<figure align="center">
  <img src="https://s41.ax1x.com/2026/06/13/pmMXEE6.md.png"
  border="0" />
  <figcaption>ChatGPT接入的不同应用</figcaption>
</figure>

### 增加规划
- [ ] 总结一下各个省份高考的试卷以及是否自主命题，文理分科，以及3+1+2的试卷的不同，并把它做成一个网站
- [ ] 用不同的AI求解2026高考的试卷题目
- [ ] 看一下GPT联网搜索的本质是否是一个爬虫
- [ ] 看一下skill的本质是如何书写的
- [ ] 练习签名
- [ ] 研究考公、考编、事业编的区别、
- [ ] 如何将每日抓取的新闻通过小红书、微信公众号、飞书文档发布
- [ ] 做一个关于足球世界杯的网站
- [ ] 什么是GDP
### 最紧急
- [ ] 看一下黄山的旅游路线以及注意事项



<figure align="center">
  <img src="https://i.imgur.com/QC1ik2u.png"
  border="0" />
  <figcaption>CPU分类</figcaption>
</figure>


<figure align="center">
  <img src="https://i.imgur.com/Dz18s8r.png"
  border="0" />
  <figcaption>V2findr对话知识总结01</figcaption>
</figure>

<figure align="center">
  <img src="https://i.imgur.com/y633cal.png"
  border="0" />
  <figcaption>V2findr对话知识总结02</figcaption>
</figure>

<figure align="center">
  <img src="https://i.imgur.com/ZiyP3Ux.png"
  border="0" />
  <figcaption>V2findr对话知识总结03</figcaption>
</figure>

<figure align="center">
  <img src="https://i.imgur.com/bSAATew.png"
  border="0" />
  <figcaption>V2findr对话知识总结04</figcaption>
</figure>

<figure align="center">
  <img src="https://i.imgur.com/NlUvwFc.png"
  border="0" />
  <figcaption>1、V2ray-Collector 项目定位与整体流程</figcaption>
</figure>


<figure align="center">
  <img src="https://i.imgur.com/iS1O0fl.png"
  border="0" />
  <figcaption>2、Github Actions与两个工作流</figcaption>
</figure>

<figure align="center">
  <img src="https://i.imgur.com/FpkY0up.png"
  border="0" />
  <figcaption>3、Tokens、Secrets与常见报错</figcaption>
</figure>

<figure align="center">
  <img src="https://i.imgur.com/CDyrs6r.png"
  border="0" />
  <figcaption>4、V2ray-Collector 项目原始地址、节点测试与导入</figcaption>
</figure>

<figure align="center">
  <img src="https://i.imgur.com/jX0yT2m.png"
  border="0" />
  <figcaption>5、V2ray-Collector 项目定时抓取配置与运行时间</figcaption>
</figure>

### 图片总结
<figure align="center">
  <img src="https://i.imgur.com/JTMTkf2.png"
  border="0" />
  <figcaption>2026.6.12图片总结/figcaption>
</figure>



MACD线 = 12日EMA - 26日EMA
信号线 = MACD线的9日EMA
柱状图 = MACD线 - 信号线

MA20：最近20天价格简单平均，每一天权重差不多。
EMA20：也是看最近20天，但越靠近今天的价格权重越高。
所以 EMA 的特点是：
价格上涨时，EMA反应更快
价格下跌时，EMA也更快拐头

RSI:相对强弱指数，用来衡量一段时间的涨跌幅度，如果一段时间的涨幅大于跌幅，RSI就会上升，反之亦然。