# 每月200元搞定VPN+Claude Pro+干净静态IP

旧Claude账号最近使用时突然提示要门户验证，推测原因可能是直接挂了VPN，也没开虚拟网卡，导致漏IP然后被封了。于是最近花了一些时间从零开始折腾一个 Claude 账号。

从 Google 账号、美区 Apple ID，到 Claude 注册、Pro 订阅，再到静态 IP、KYC 验证，中间涉及的东西还挺多。

原本以为注册一个账号、付个订阅费就完事了，实际操作下来发现，真正需要考虑的并不只是注册本身，还有后续能不能稳定使用。

尤其是打算长期使用 Claude Code 的话，账号和订阅环境最好一开始就规划好。

我把这次涉及的操作和一些研究记录整理了一下。既是给自己留个档，也希望能给有类似需求的人提供一点参考。

先说成本。

目前我的方案，每个月大概需要 200 元：

- VPN代理：26 元/月（4美元）

- 静态 IP：26 元/月（4美元）

- Claude Pro：130 元/月（20美元）

- 验证码：约 1 元（0.几美元）

另外还有一次性的 persona KYC 相关支出，记录为 100-200 元不等。（订阅pro之后就跳了，不知道是创建账号的时候环境有问题还是什么，但persona比portal好过）

这些是我当时记录的实际费用，不代表现在的市场价格。

## 一、先把账号和付款问题解决

我的注册方案涉及两个账号：Google 账号和美区 Apple ID。

Google 账号主要用于 Claude 注册，美区 Apple ID 则用于 App Store 订阅付款。

具体流程是：

1.  准备 Google 账号。

2.  使用Google 账号创建美区 Apple ID，完成必要的账号验证。

3.  使用 Apple 礼品卡给 Apple ID 充值。

4.  使用 Google 账号注册 Claude。

5.  通过美区 Apple ID 完成 Pro 订阅。

Google账号就不讲了，注册简单。美区 Apple ID 的注册过程中，我使用了 HeroSMS （<https://hero-sms.com/>）接收验证码，你也可以选其他接码平台。

<img src="./media/image1.png" style="width:5.75972in;height:2.35139in" />

先充值，然后左侧选美国，显示0.13\$，期间有可能提示无法验证，说明这个号被用太多了，多换几次号就行，没接到短信验证码也不要钱。

这里有个问题值得单独说一下：第三方接码平台的号码不能长期持有。如果后续账号登录需要再次验证手机号就会比较麻烦，最好在号码有效期内登录2台设备，后面能直接在设备上接收代码。

所以，长期使用的话，账号恢复方式一定要提前考虑，有固定的海外手机号更好了。

Apple 礼品卡直接在官网买（<https://www.apple.com/shop/gift-cards>），填Apple ID对应的Google邮箱，充值之前确认地区和账号匹配。

<img src="./media/image2.png" style="width:5.76319in;height:1.83611in" />

进入礼品卡页面，Recipient Email Address填Google邮箱地址。

<img src="./media/image3.png" style="width:5.76181in;height:6.39653in" />

最后用支持外币支付的国内信用卡就可以了，visa或万事达，等一会儿之后去邮箱查兑换码。

<img src="./media/image4.png" style="width:5.76736in;height:7.02153in" />

这个PIN码就是了，打开appstore兑换即可。

注册Claude账号也用邮箱+heroSMS验证手机号，与apple类似。

最后一步，订阅pro，我看网上很多人说不要一创建账号就立刻订阅，要在free下问1-2天问题，再充值，这个大家自行考虑。订阅pro要在手机claude app上操作，新号没有填过账单地址，充值的时候会弹出填地址的页面，**此时一定要注意填写美国免税州的地址，否则每次要多花2\$左右**。俄勒冈州（OR）、特拉华州（DE）、蒙大拿州（MT）、新罕布什尔州（NH）和阿拉斯加州（AK）。可以用美国地址生成器生成真实地址（<https://www.meiguodizhi.com/>），直接填就可以了。

<img src="./media/image5.png" style="width:5.76597in;height:6.64583in" />

## 二、网络环境怎么选？

这部分我前后研究了不少时间。

一开始比较纠结的是 VPS 和静态 IP。

VPS 本质上是一台远程服务器，可以自己部署和管理网络服务。

静态 IP 关注的则是出口地址相对固定，相对简单。

配好之后应该是下面的链路：

<img src="./media/image6.png" style="width:5.75972in;height:3.84028in" />

后来我的想法是，没必要一上来就把事情搞复杂，先用简单的试一试。

于是先尝试静态 IP，我用的IPRoyal的静态IP（<https://dashboard.iproyal.com/>），便宜并且支持支付宝直接付款，目前也没出问题，用IP检测网站查了也是ISP的。

<img src="./media/image7.png" style="width:5.76458in;height:5.43819in" />

买完之后会给你IP地址，拿着先去查一下是不是家宽，推荐2个查ip的网站，访问之后自动出结果：

1.  [**<u>https://ipinfo.io</u>**](https://ipinfo.io/)

2.  [**<u>https://ping0.cc</u>**](https://ping0.cc/)

ASN Type 值为 ISP 即代表为家庭 IP， Privacy 要确保其值为 False。如果不满足上述条件，**请立刻联系客服更换**，理由是 IP 不安全。

<img src="./media/image8.png" style="width:5.7625in;height:4.35069in" />

查完之后在详情页把协议改成socks5。

<img src="./media/image9.jpeg" style="width:5.76458in;height:4.86389in" />

## 三、手机和电脑怎么配置？

手机只涉及充值这一下，后续就不要用手机打开claude app了，避免漏IP。愿意搞的话搜一下shadowrocket怎么配链式代理就行，也比较简单。

主要说一下电脑，先安装一个Clash Verge软件，然后把你VPN的配置一键导入进去，基本每家都有一键导入功能吧。

导入之后点击订阅，新建一个本地配置。

<img src="./media/image10.png" style="width:3.10417in;height:1.70833in" />

右键编辑文件，把配置贴进去，根据自己的情况修改：

```yaml
mixed-port: 7897 #和Clash设置里面保持一致
allow-lan: false
mode: rule #配置不同网站不同规则
ipv6: true
proxies:
  - 填你VPN的某一个节点信息，从一键导入的配置里面复制，如美国 02
  - name: "静态IP代理"
    type: socks5
    server: 你购买的静态IP # 替换，例如 127.0.0.1
    port: 你购买的静态IP端口 # 替换，例如 2370
    username: "你购买的静态IP用户名" # 替换，例如 "dwddcdeew"
    password: "你购买的静态IP密码" # 替换，例如 "mcdeyncdw"
    udp: true
    dialer-proxy: "填上面的VPN节点信息的name字段，如美国 02" # 让一个代理节点通过另一个代理节点建立连接，从而实现链式代理。
proxy-groups:
  - name: AI服务
    type: select
    proxies:
      - 静态IP代理
  - name: "其他流量"
    type: select
    proxies:
      - "美国 02"
rules:
  - DOMAIN-KEYWORD,anthropic,AI服务 # claude走静态IP
  - DOMAIN-KEYWORD,claude,AI服务 # claude走静态IP
  - DOMAIN-SUFFIX,claude.ai,AI服务 # claude走静态IP
  - DOMAIN-SUFFIX,anthropic.com,AI服务 # claude走静态IP
  # 中间可以配置国内网站直连
  - "DOMAIN-SUFFIX,acetaffy.club,DIRECT"
  - "DOMAIN-SUFFIX,acfun.tv,DIRECT"
  - "DOMAIN-SUFFIX,acg.tv,DIRECT"
  - "DOMAIN-SUFFIX,acgvideo.com,DIRECT"
  - "DOMAIN-SUFFIX,acm.org,DIRECT"
  - "DOMAIN-SUFFIX,acplay.net,DIRECT"
  - "DOMAIN-SUFFIX,acs.org,DIRECT"
  - "DOMAIN-SUFFIX,acwing.com,DIRECT"
  - "DOMAIN-SUFFIX,adimages.sina.com.hk,DIRECT"
  - "DOMAIN-SUFFIX,admin5.com,DIRECT"
  - "DOMAIN-SUFFIX,adobesc.com,DIRECT"
  - "DOMAIN-SUFFIX,adxvip.com,DIRECT"
  - "DOMAIN-SUFFIX,af-south-1.myhuaweicloud.com,DIRECT"
  - "DOMAIN-SUFFIX,afdian.net,DIRECT"
  - "DOMAIN-SUFFIX,afdiancdn.com,DIRECT"
  - "DOMAIN-SUFFIX,afp.adchina.com,DIRECT"
  - "DOMAIN-SUFFIX,afzhan.com,DIRECT"
  - "DOMAIN-SUFFIX,agconnect.link,DIRECT"
  - "DOMAIN-SUFFIX,agora.io,DIRECT"
  - "DOMAIN-SUFFIX,agoralab.co,DIRECT"
  - "DOMAIN-SUFFIX,agrantsem.com,DIRECT"
  - "DOMAIN-SUFFIX,ahitv.com,DIRECT"
  - "DOMAIN-SUFFIX,aiaa.org,DIRECT"
  - "DOMAIN-SUFFIX,aicdn.com,DIRECT"
  - "DOMAIN-SUFFIX,aichaoxing.com,DIRECT"
  - "DOMAIN-SUFFIX,aicoinstorge.com,DIRECT"
  - "DOMAIN-SUFFIX,aiemy.com,DIRECT"
  - "DOMAIN-SUFFIX,aiganggu.com,DIRECT"
  - "DOMAIN-SUFFIX,aiketour.com,DIRECT"
  - "DOMAIN-SUFFIX,aiops.com,DIRECT"
  - "DOMAIN-SUFFIX,aip.org,DIRECT"
  - "DOMAIN-SUFFIX,aipage.com,DIRECT"
  - "DOMAIN-SUFFIX,aipai.com,DIRECT"
  - MATCH,其他流量 #默认情况走美国节点
```

为什么要这么配？如果是全局模式，所有流量都走同一个代理出口，日常访问国内网站和其他服务会受到影响，网速会很慢。所以我考虑的是按用途区分网络流量，让不同服务使用合适的连接方式。

其中rules是配置的分流规则，可以自行配置，把claude相关的都配置走静态IP；然后DIRECT代表直连，连VPN都不走；MATCH代表默认情况，走VPN的节点。

## 四、关于KYC

我是付款之后弹了KYC，然后直接在网上找了代过的服务，基本都是用韩国资料验证的，具体怎么搞不太清楚，花了180rmb。过完就可以正常使用了。

这次折腾下来，我最大的感受是：注册和付款只是开始，后续可以使用指纹浏览器应对需要网页登录claude的情况。

这篇先把整体过程记录下来。具体配置和验证细节，后续再逐项补充。
