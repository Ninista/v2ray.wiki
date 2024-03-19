<div data-view-component="true" class="Layout-main">          <div id="wiki-body" class="gollum-markdown-content">
              <div class="markdown-body">
                <div>
<p>搭建 V2Ray 看这篇文章就够了！这是最详细的 V2Ray 搭建教程，详细的图文教程确保你可以百分百成功搭建 V2Ray 使用。</p>
<div class="markdown-heading"><h2 id="user-content-前言" class="heading-element">前言</h2><a id="user-content-前言" class="anchor" aria-label="Permalink: 前言" href="#前言"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>此 V2Ray 教程完完全全是为小白准备的，从购买 VPS 到使用 SSH 登录并使用 V2Ray 一键安装脚本配置 V2Ray</p>
<p>详细的图文教程确保你可以百分百成功搭建 V2Ray 使用，哪怕你是第一次接触这些陌生的东西。</p>
<p>由于 V2Ray 的配置对于小白来说是非常不友好的，</p>
<p>所以此 V2Ray 教程的 V2Ray 服务器端配置将会使用我本人撰写的 <a href="https://github.com/233boy/v2ray/wiki/V2Ray%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85%E8%84%9A%E6%9C%AC">V2Ray一键安装脚本</a></p>
<p>这是一个对小白友好的 V2Ray 一键脚本，简化 V2Ray 安装和管理，你还可以快速打开 BBR 来优化 V2Ray</p>
<div class="markdown-heading"><h2 id="user-content-v2ray" class="heading-element">V2Ray</h2><a id="user-content-v2ray" class="anchor" aria-label="Permalink: V2Ray" href="#v2ray"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>官网：<a href="https://www.v2fly.org/" rel="nofollow">https://www.v2fly.org/</a></p>
<p><a href="https://www.v2fly.org/" rel="nofollow">V2Ray(Project V)</a> 相对于 Shadowsocks，V2Ray 更像全能选手，拥有更多可选择的协议 / 传输载体 (Socks、HTTP、TLS、TCP、mKCP、WebSocket )，还有强大的路由功能，不仅仅于此，它亦包含 Shadowsocks 组件，你只需要安装 V2Ray，你就可以使用所有的 V2Ray 相关的特性包括使用 Shadowsocks，由于 V2Ray 是使用 GO 语言所撰写的，天生的平台部署优势，下载即可使用，当然啦，由于 V2Ray 的配置相对来说是很繁琐的，毫无夸张的说</p>
<p>但是有了本人所写的 <a href="https://github.com/233boy/v2ray/wiki/V2Ray%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85%E8%84%9A%E6%9C%AC">V2Ray一键安装脚本</a> 加持下，使用 V2Ray 便会显得轻松多了。</p>
<div class="markdown-heading"><h2 id="user-content-流程" class="heading-element">流程</h2><a id="user-content-流程" class="anchor" aria-label="Permalink: 流程" href="#流程"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>总结一下此文章的大致流程，此 V2Ray 教程可百分百帮助你搭建 V2Ray 使用，哪怕你是第一次接触这些陌生的东西。</p>
<ul>
<li>购买一个 VPS<br>
想要搭建 V2Ray，就必须要拥有一台 VPS。<br>
</li>
<li>获取 VPS 信息<br>
我们必须要知道 VPS IP 地址，root 用户密码，SSH 端口<br>
</li>
<li>安装 Xshell<br>
Xshell 是一个 SSH 客户端，要登录 VPS，当然需要 SSH 客户端<br>
</li>
<li>登录 VPS<br>
使用 Xshell 配置 VPS SSH 信息，然后登录<br>
</li>
<li>安装 V2Ray<br>
极速安装，全程自动<br>
</li>
<li>V2Ray 安装完成<br>
此时你可以使用客户端配置 V2Ray 使用了<br>
</li>
<li>V2Ray 高级玩法<br>
配置 VMess-WS-TLS ， VLESS-gRPC-TLS，动态端口等<br>
<br>
</li>
</ul>
<div class="markdown-heading"><h2 id="user-content-机场推荐" class="heading-element">机场推荐</h2><a id="user-content-机场推荐" class="anchor" aria-label="Permalink: 机场推荐" href="#机场推荐"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>如果你只是单纯的翻，墙需求，可以购买机场的，不用自己搭建什么的，省心省力。</p>
<p>机场推荐： <a href="https://on.affpass.com/go/jms" rel="nofollow">Just My Socks</a></p>
<p><a href="https://on.affpass.com/go/jms" rel="nofollow">Just My Socks</a> 是搬瓦工提供的 Shadowsocks &amp; V2Ray 服务，不怕跑路，非国人商家，无须担心 IP 被墙问题。</p>
<p>购买教程：
<a href="https://bwgjms.com/post/how-to-buy-justmysocks/" rel="nofollow">
Just My Socks 详细图文购买教程  
</a>
</p>
<div class="markdown-heading"><h2 id="user-content-购买一个vps" class="heading-element">购买一个VPS</h2><a id="user-content-购买一个vps" class="anchor" aria-label="Permalink: 购买一个VPS" href="#购买一个vps"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>想要搭建 V2Ray， 拥有一个 VPS 是必需的。</p>
<p>我们推荐使用：<a href="https://on.affpass.com/go/bwg" rel="nofollow">搬瓦工（Bandwagon Host）</a> VPS 来搭建 V2Ray</p>
<p>搬瓦工是一个对中国用户极度友好的 VPS 商家，有香港，CN2 GIA 优化线路，并且支持支付宝付款，当然也是支持退款的！</p>
<p>推荐购买的搬瓦工套餐如下，提醒，按住 <code>Ctrl</code> 键点击购买链接即可在新窗口打开。</p>
<table role="table">
<thead>
<tr>
<th align="center">线路</th>
<th align="center">CPU</th>
<th align="center">内存</th>
<th align="center">硬盘</th>
<th align="center">带宽</th>
<th align="center">流量</th>
<th align="center">价格</th>
<th align="center">链接</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">香港</td>
<td align="center">2 核</td>
<td align="center">2048 MB</td>
<td align="center">40 GB</td>
<td align="center">1 G</td>
<td align="center">500GB / 月</td>
<td align="center"><strong>$89.99 / 月</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/95" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">香港</td>
<td align="center">4 核</td>
<td align="center">4096 MB</td>
<td align="center">80 GB</td>
<td align="center">1 G</td>
<td align="center">1000GB / 月</td>
<td align="center">$155.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/96" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">香港</td>
<td align="center">6 核</td>
<td align="center">8192 MB</td>
<td align="center">160 GB</td>
<td align="center">1 G</td>
<td align="center">2000GB / 月</td>
<td align="center">$299.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/97" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">香港</td>
<td align="center">8 核</td>
<td align="center">16384 MB</td>
<td align="center">320 GB</td>
<td align="center">1 G</td>
<td align="center">4000GB / 月</td>
<td align="center">$589.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/98" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">香港</td>
<td align="center">10 核</td>
<td align="center">32768 MB</td>
<td align="center">640 GB</td>
<td align="center">1 G</td>
<td align="center">6000GB / 月</td>
<td align="center">$989.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/122" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">香港</td>
<td align="center">12 核</td>
<td align="center">65536 MB</td>
<td align="center">1280 GB</td>
<td align="center">1 G</td>
<td align="center">8000GB / 月</td>
<td align="center">$1889.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/124" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center"><strong>限时推荐，CN2 GIA</strong></td>
<td align="center">1 核</td>
<td align="center">512MB</td>
<td align="center">10 GB</td>
<td align="center">1G</td>
<td align="center">500GB / 月</td>
<td align="center"><strong>$49.99 / 年</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/94" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center"><strong>限时推荐，CN2 GIA</strong></td>
<td align="center">2 核</td>
<td align="center">2GB</td>
<td align="center">40 GB</td>
<td align="center">2.5G</td>
<td align="center">1000GB / 月</td>
<td align="center"><strong>$89.90 / 年</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/132" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">2 核</td>
<td align="center">1 GB</td>
<td align="center">20 GB</td>
<td align="center"><strong>2.5 G</strong></td>
<td align="center">1000GB / 月</td>
<td align="center"><strong>$49.99 / 季</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/87" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">3 核</td>
<td align="center">2 GB</td>
<td align="center">40 GB</td>
<td align="center"><strong>2.5 G</strong></td>
<td align="center">2000GB / 月</td>
<td align="center">$89.99 / 季</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/88" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">4 核</td>
<td align="center">4 GB</td>
<td align="center">80 GB</td>
<td align="center"><strong>2.5 G</strong></td>
<td align="center">3000GB / 月</td>
<td align="center">$56.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/89" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">6 核</td>
<td align="center">8 GB</td>
<td align="center">160 GB</td>
<td align="center"><strong>5 G</strong></td>
<td align="center">5000GB / 月</td>
<td align="center">$86.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/90" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">8 核</td>
<td align="center">16 GB</td>
<td align="center">320 GB</td>
<td align="center"><strong>5 G</strong></td>
<td align="center">8000GB / 月</td>
<td align="center">$159.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/91" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">10 核</td>
<td align="center">32 GB</td>
<td align="center">640 GB</td>
<td align="center"><strong>10 G</strong></td>
<td align="center">10000GB / 月</td>
<td align="center">$289.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/92" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">12 核</td>
<td align="center">64 GB</td>
<td align="center">1280 GB</td>
<td align="center"><strong>10 G</strong></td>
<td align="center">12000GB / 月</td>
<td align="center">$549.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/93" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center">日本</td>
<td align="center">2 核</td>
<td align="center">2 GB</td>
<td align="center">40 GB</td>
<td align="center">1.2 G</td>
<td align="center">500GB / 月</td>
<td align="center">$89.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/108" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">日本</td>
<td align="center">4 核</td>
<td align="center">4 GB</td>
<td align="center">80 GB</td>
<td align="center">1.2 G</td>
<td align="center">1000GB / 月</td>
<td align="center">$159.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/109" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">日本</td>
<td align="center">6 核</td>
<td align="center">8 GB</td>
<td align="center">160 GB</td>
<td align="center">1.2G</td>
<td align="center">2000GB / 月</td>
<td align="center">$299.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/110" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">日本</td>
<td align="center">8 核</td>
<td align="center">16 GB</td>
<td align="center">320 GB</td>
<td align="center">1.2 G</td>
<td align="center">4000GB / 月</td>
<td align="center">$589.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/111" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">日本</td>
<td align="center">10 核</td>
<td align="center">32768 MB</td>
<td align="center">640 GB</td>
<td align="center">1.2 G</td>
<td align="center">6000GB / 月</td>
<td align="center">$989.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/123" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">日本</td>
<td align="center">12 核</td>
<td align="center">65536 MB</td>
<td align="center">1280 GB</td>
<td align="center">1.2 G</td>
<td align="center">8000GB / 月</td>
<td align="center">$1889.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/125" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center">迪拜</td>
<td align="center">2 核</td>
<td align="center">1 GB</td>
<td align="center">20 GB</td>
<td align="center">1 G</td>
<td align="center">500GB / 月</td>
<td align="center">$19.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/114" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">迪拜</td>
<td align="center">3 核</td>
<td align="center">2 GB</td>
<td align="center">40 GB</td>
<td align="center">1 G</td>
<td align="center">1000GB / 月</td>
<td align="center">$32.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/115" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">迪拜</td>
<td align="center">4 核</td>
<td align="center">4 GB</td>
<td align="center">80 GB</td>
<td align="center">1 G</td>
<td align="center">2000GB / 月</td>
<td align="center">$56.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/116" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">迪拜</td>
<td align="center">6 核</td>
<td align="center">8 GB</td>
<td align="center">160 GB</td>
<td align="center">1 G</td>
<td align="center">3000GB / 月</td>
<td align="center">$86.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/117" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">迪拜</td>
<td align="center">8 核</td>
<td align="center">16 GB</td>
<td align="center">320 GB</td>
<td align="center">1 G</td>
<td align="center">4000GB / 月</td>
<td align="center">$159.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/118" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">迪拜</td>
<td align="center">10 核</td>
<td align="center">32 GB</td>
<td align="center">640 GB</td>
<td align="center">1 G</td>
<td align="center">5000GB / 月</td>
<td align="center">$289.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/119" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">迪拜</td>
<td align="center">12 核</td>
<td align="center">64 GB</td>
<td align="center">1280 GB</td>
<td align="center">1 G</td>
<td align="center">6000GB / 月</td>
<td align="center">$549.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/120" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center">CN2</td>
<td align="center">1 核</td>
<td align="center">1024 MB</td>
<td align="center">20 GB</td>
<td align="center">1 G</td>
<td align="center">1000GB / 月</td>
<td align="center"><strong>$49.99 / 年</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/57" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2</td>
<td align="center">1 核</td>
<td align="center">2048 MB</td>
<td align="center">40 GB</td>
<td align="center">1 G</td>
<td align="center">2000GB / 月</td>
<td align="center">$52.99 / 半年</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/58" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2</td>
<td align="center">2 核</td>
<td align="center">4096 MB</td>
<td align="center">80 GB</td>
<td align="center">1 G</td>
<td align="center">3000GB / 月</td>
<td align="center">$59.99 / 季</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/59" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2</td>
<td align="center">2 核</td>
<td align="center">8 GB</td>
<td align="center">160 GB</td>
<td align="center">1 G</td>
<td align="center">5000GB / 月</td>
<td align="center">$39.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/67" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2</td>
<td align="center">3 核</td>
<td align="center">16 GB</td>
<td align="center">320 GB</td>
<td align="center">1 G</td>
<td align="center">8000GB / 月</td>
<td align="center">$79.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/68" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2</td>
<td align="center">3 核</td>
<td align="center">16 GB</td>
<td align="center">320 GB</td>
<td align="center">1 G</td>
<td align="center">12000GB / 月</td>
<td align="center">$99.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/106" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2</td>
<td align="center">3 核</td>
<td align="center">16 GB</td>
<td align="center">320 GB</td>
<td align="center">1 G</td>
<td align="center">16000GB / 月</td>
<td align="center">$129.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/107" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center">普通</td>
<td align="center">2 核</td>
<td align="center">1024 MB</td>
<td align="center">20 GB</td>
<td align="center">1 G</td>
<td align="center">1 TB / 月</td>
<td align="center"><strong>$49.99 / 年</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/44" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">普通</td>
<td align="center">3 核</td>
<td align="center">2 GB</td>
<td align="center">40 GB</td>
<td align="center">1 G</td>
<td align="center">2 TB / 月</td>
<td align="center">$52.99 / 半年</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/45" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">普通</td>
<td align="center">4 核</td>
<td align="center">4 GB</td>
<td align="center">80 GB</td>
<td align="center">1 G</td>
<td align="center">3 TB / 月</td>
<td align="center">$19.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/46" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">普通</td>
<td align="center">5 核</td>
<td align="center">8 GB</td>
<td align="center">160 GB</td>
<td align="center">1 G</td>
<td align="center">4 TB / 月</td>
<td align="center">$39.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/47" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">普通</td>
<td align="center">6 核</td>
<td align="center">16 GB</td>
<td align="center">320 GB</td>
<td align="center">1 G</td>
<td align="center">5 TB / 月</td>
<td align="center">$79.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/48" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">普通</td>
<td align="center">7 核</td>
<td align="center">24 GB</td>
<td align="center">480 GB</td>
<td align="center">1 G</td>
<td align="center">6 TB / 月</td>
<td align="center">$119.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/49" rel="nofollow">购买</a></td>
</tr>
</tbody>
</table>
<p>选择哪个套餐？如果你不知道选择哪个套餐<br>
下面这是最常见的购买套餐</p>
<table role="table">
<thead>
<tr>
<th align="center">线路</th>
<th align="center">CPU</th>
<th align="center">内存</th>
<th align="center">硬盘</th>
<th align="center">带宽</th>
<th align="center">流量</th>
<th align="center">价格</th>
<th align="center">链接</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center"><strong>限时推荐，CN2 GIA</strong></td>
<td align="center">1 核</td>
<td align="center">512MB</td>
<td align="center">10 GB</td>
<td align="center">1G</td>
<td align="center">500GB / 月</td>
<td align="center"><strong>$49.99 / 年</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/94" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center"><strong>限时推荐，CN2 GIA</strong></td>
<td align="center">2 核</td>
<td align="center">2GB</td>
<td align="center">40 GB</td>
<td align="center">2.5G</td>
<td align="center">1000GB / 月</td>
<td align="center"><strong>$89.90 / 年</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/132" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">普通</td>
<td align="center">2 核</td>
<td align="center">1024 MB</td>
<td align="center">20 GB</td>
<td align="center">1 G</td>
<td align="center">1 TB / 月</td>
<td align="center"><strong>$49.99 / 年</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/44" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2</td>
<td align="center">1 核</td>
<td align="center">1024 MB</td>
<td align="center">20 GB</td>
<td align="center">1 G</td>
<td align="center">1000GB / 月</td>
<td align="center"><strong>$49.99 / 年</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/57" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">2 核</td>
<td align="center">1 GB</td>
<td align="center">20 GB</td>
<td align="center"><strong>2.5 G</strong></td>
<td align="center">1000GB / 月</td>
<td align="center"><strong>$49.99 / 季</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/87" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">迪拜</td>
<td align="center">2 核</td>
<td align="center">1 GB</td>
<td align="center">20 GB</td>
<td align="center">1 G</td>
<td align="center">500GB / 月</td>
<td align="center">$19.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/114" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">香港</td>
<td align="center">2 核</td>
<td align="center">2048 MB</td>
<td align="center">40 GB</td>
<td align="center">1 G</td>
<td align="center">500GB / 月</td>
<td align="center"><strong>$89.99 / 月</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/95" rel="nofollow">购买</a></td>
</tr>
</tbody>
</table>
<p>没有找到合适的套餐？你可以前往官网详细查看：<a href="https://on.affpass.com/go/bwg" rel="nofollow">https://bwh89.net/cart.php</a></p>
<p>哪个套餐好？<br>
一般来说，<strong>推荐购买 香港线路</strong> 或 <strong>CN2 GIA 线路</strong>，或者哪个便宜选择那个，说着当然如果你使用量比较多或者想要分享给同学和朋友一起用的话，选择合适的套餐即可。又或者你土豪的话，选择最贵的也行。</p>
<p><strong>VPS 速度：香港线路 &gt; 日本线路 &gt; CN2 GIA 线路 &gt; CN2 线路 &gt; 普通线路</strong></p>
<p><strong>香港套餐 VPS 的速度最快。</strong> 如果你非常在乎速度的话，建议购买香港线路的 VPS，当然，但价格贵，流量相对其他套餐来说也是比较少的……退一步的选择是 <code>CN2 GIA</code> 线路，这个线路的速度也比较好。</p>
<p>线路是比较重要的，像香港和 CN2 GIA 线路到晚上一般不会怎么炸，普通线路的到了晚上可能会出现很慢慢的感觉。</p>
<p>我本人比较推荐 <code>CN2 GIA</code> 线路，稳定性，速度与价格适中选择。</p>
<p>当然啦！如果你觉得价格太贵了，推荐你查看一下 
<a href="https://justmysocks.xyz/justmysocks-v2ray/" rel="nofollow">
Just My Socks  
</a>
，搬瓦工官方出品的代理服务，优质的 CN2 GIA 线路，<strong>每月仅需 $2.88 起！</strong>再也不用自己折腾搭建了，<strong>最最最最重要的是：被墙自动换 IP，无须担心 IP 被墙！</strong></p>
<p>Just My Socks 购买教程在这里：
<a href="https://justmysocks.xyz/justmysocks-v2ray/" rel="nofollow">
Just My Socks 购买及使用  
</a>
</p>
<p>毫无疑问！绝对的一分钱一分货。</p>
<blockquote>
<p>如果出现 out of stock 这样的提示，那就是这个套餐卖完了，选择其他套餐即可。</p>
</blockquote>
<div class="markdown-heading"><h2 id="user-content-添加到购物车" class="heading-element">添加到购物车</h2><a id="user-content-添加到购物车" class="anchor" aria-label="Permalink: 添加到购物车" href="#添加到购物车"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>在上面表格中选择想要购买的套餐，然后点击 <code>购买</code> 即可。</p>
<p>将 VPS 添加到购物车</p>
<img src="https://camo.githubusercontent.com/6d53cf4834694794ff79163628568842d449e1954d90089bf5a27c9161e0331e/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313638343734323638322e706e67" alt="" data-canonical-src="https://i.loli.net/2018/11/18/5bf1684742682.png">
<p>说明一下，在Billing Cycle选项那里选择：<code>$xxxx USD Annually</code>，按年付的意思</p>
<p><strong>推荐按年付，比按月付最高可省55%的钱</strong></p>
<p>如果你选择购买 <code>CN2 GIA</code> 的线路</p>
<p>在添加到购物车的时候，<code>Location</code> 的选项，可以选择 <code>JP - Equinix Osaka Softbank (JPOS_1)</code></p>
<p>这样来就是使用日本软银线路</p>
<p>然后点击<code>Add To Cart</code></p>
<div class="markdown-heading"><h2 id="user-content-结算" class="heading-element">结算</h2><a id="user-content-结算" class="anchor" aria-label="Permalink: 结算" href="#结算"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>推荐使用搬瓦工优惠码：
<a href="https://on.affpass.com/go/bwg" rel="nofollow">BWHCCNCXVV</a>
</p>
<p>这个优惠码是搬瓦工目前最高优惠的优惠码<br>
输入优惠码之后点击 <code>Validate Code &gt;&gt;</code></p>
<img src="https://camo.githubusercontent.com/b8132bffd7a8d6b560031165bdf1684a788db34d8446aa10696c254488507ec4/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313638343734343233632e706e67" alt="输入优惠码" data-canonical-src="https://i.loli.net/2018/11/18/5bf168474423c.png">
<p>然后点击 <code>Checkout</code><br>
如下图所示：已经使用搬瓦工优惠码</p>
<img src="https://camo.githubusercontent.com/3a817863da5c926105c8586c6eeb3158e69e530016557251506bea7c6d4e78e8/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313638343730336365632e706e67" alt="Checkout" data-canonical-src="https://i.loli.net/2018/11/18/5bf1684703cec.png">
<p>然后会提示你注册账号 （如果你没账号或者还没登录）<br>
请按照下面图片提示来填写~</p>
<img src="https://camo.githubusercontent.com/6df6a46fde207494e14ce9bd93e3fc3255947ecda2536b4d6668e2e0070bdc1f/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313664613638333263362e706e67" alt="Checkout now" data-canonical-src="https://i.loli.net/2018/11/18/5bf16da6832c6.png">
<p>要注意的是，Country 选项记得选择 <code>China</code>，Payment Method 选择 <code>Alipay</code><br>
不要忘了勾上 I have read and agree to the Terms of Service<br>
然后 <code>Complete Order</code></p>
<div class="markdown-heading"><h2 id="user-content-付款" class="heading-element">付款</h2><a id="user-content-付款" class="anchor" aria-label="Permalink: 付款" href="#付款"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>点击 <code>Pay now</code></p>
<p>之后便会跳转到支付宝付款界面，完成付款即可</p>
<img src="https://camo.githubusercontent.com/2b710c103aecabef34f328cb42e8928d8373f61151af315992eb0434d3118cea/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313638343733323137352e706e67" alt="Pay now" data-canonical-src="https://i.loli.net/2018/11/18/5bf1684732175.png">
<div class="markdown-heading"><h2 id="user-content-获取vps信息" class="heading-element">获取VPS信息</h2><a id="user-content-获取vps信息" class="anchor" aria-label="Permalink: 获取VPS信息" href="#获取vps信息"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>确保你已经成功付款之后</p>
<p>打开：<a href="https://bwh89.net/services" rel="nofollow">https://bwh89.net/services</a></p>
<p>在 Manage 那选择 <code>Open KiwiVM</code></p>
<p>如果出现以下界面，稍等一会，等待资源分配即可。</p>
<img src="https://camo.githubusercontent.com/14b99238cd6ddb32c819d65305f60465596299765adfc9ae8d4f820b2c03e3d9/68747470733a2f2f692e6c6f6c692e6e65742f323031372f30392f30352f353961653861386663383365322e6a7067" alt="Task in progress" data-canonical-src="https://i.loli.net/2017/09/05/59ae8a8fc83e2.jpg">
<p>等待两三分钟，刷新一下。<br>
这是已经在运行的界面，请记下 <code>IP address</code>然后点击 <code>stop</code></p>
<img src="https://camo.githubusercontent.com/1b256887a84b753c06004bfb25fbc2e3e91af116441a6d8e1b76ae06c165d62c/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313638343733336365632e706e67" alt="停止VPS" data-canonical-src="https://i.loli.net/2018/11/18/5bf1684733cec.png">
<p>当出现：Great Success! Virtual server will stop in a few seconds. 相关提示</p>
<p>证明 VPS 已经停止了，我们需要重装一个系统。点击左边的 <code>Install new OS</code></p>
<p>之后选择 <code>ubuntu-22.04-x86_64</code></p>
<p>再勾上：<code>I agree that all existing data on my VPS will be lost.</code></p>
<p>然后点击 <code>Reload</code></p>
<img src="https://camo.githubusercontent.com/cf4ba023e7a145bc1019691143faddfe2cbc7194db1e94d26b031a68a6552556/68747470733a2f2f766970322e6c6f6c692e696f2f323032332f30352f31332f4464706f5a424a6752316a76746e462e706e67" alt="Install new OS" data-canonical-src="https://vip2.loli.io/2023/05/13/DdpoZBJgR1jvtnF.png">

<p>当点击 <code>Reload</code> 之后，稍等片刻将会出现下图所示的界面，</p>
<p>请务必记下： <code>You will need a new root password to access your VPS：xxxx</code></p>
<p>还有：<code>New SSH Port:</code></p>
<p>一个是 root密码，一个是 SSH端口</p>
<img src="https://camo.githubusercontent.com/ed8194f253056c4c5b3ce4d573c5f0b414a7633b2a479098f58bbcbda927dc45/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313638343733623333642e706e67" alt="Reload" data-canonical-src="https://i.loli.net/2018/11/18/5bf168473b33d.png">
<p>OK，这时我们已经获取到VPS的信息了。</p>
<div class="markdown-heading"><h2 id="user-content-安装-xshell" class="heading-element">安装 Xshell</h2><a id="user-content-安装-xshell" class="anchor" aria-label="Permalink: 安装 Xshell" href="#安装-xshell"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>Xshell 是一个易用的 SSH 客户端，要登录 VPS，当然需要 SSH 客户端</p>
<p><a href="https://cdn.netsarang.net/v7/Xshell-latest-p" rel="nofollow">Xshell 下载链接点我</a></p>
<p>下载好了就打开安装包来安装；<br>
<img src="https://camo.githubusercontent.com/e315a282028e57504a60244e53185d33eb49750ceece27c8dedae6020522d130/68747470733a2f2f63646e2e73612e6e65742f323032332f31322f31382f46744f58495748534e47376c62616f2e706e67" alt="安装Xshell" data-canonical-src="https://cdn.sa.net/2023/12/18/FtOXIWHSNG7lbao.png">
</p>
<p>接受协议<br>
<img src="https://camo.githubusercontent.com/7d44a704d02046bb1655a2cb882885f5c36b1c351cc9e6d7a556c10126d05660/68747470733a2f2f63646e2e73612e6e65742f323032332f31322f31382f6f3141583762333973357450764b662e706e67" alt="Xshell接受协议" data-canonical-src="https://cdn.sa.net/2023/12/18/o1AX7b39s5tPvKf.png">
</p>
<p>选择安装文件夹<br>
<img src="https://camo.githubusercontent.com/80a8ca571eee3b1d827eba0555700968a795254d7094316ec6f7ccae4b8565f0/68747470733a2f2f63646e2e73612e6e65742f323032332f31322f31382f584c515571665346744342374476772e706e67" alt="Xshell选择安装文件夹" data-canonical-src="https://cdn.sa.net/2023/12/18/XLQUqfSFtCB7Dvw.png">
</p>
<p>选择程序文件夹<br>
<img src="https://camo.githubusercontent.com/a981dfef3163bc23088a638295663597382b5fd2b327e5c2377781cca6102d65/68747470733a2f2f63646e2e73612e6e65742f323032332f31322f31382f7133786d6f64774a466349624732482e706e67" alt="Xshell选择程序文件夹" data-canonical-src="https://cdn.sa.net/2023/12/18/q3xmodwJFcIbG2H.png">
</p>
<p>安装状态<br>
<img src="https://camo.githubusercontent.com/b041898a1c2792e998b29cb05e5a92367f2731fe84e26dec051103b6153e11c5/68747470733a2f2f63646e2e73612e6e65742f323032332f31322f31382f745a786d774b4e6b326963734f4d502e706e67" alt="Xshell安装状态" data-canonical-src="https://cdn.sa.net/2023/12/18/tZxmwKNk2icsOMP.png">
</p>
<p>安装完成<br>
<img src="https://camo.githubusercontent.com/a70acbc7fb2ae4d8bbcdc9fab2a3442919d3e689cfc6ae62aacf8191304e2b0c/68747470733a2f2f63646e2e73612e6e65742f323032332f31322f31382f55356d526a6465467437694344416c2e706e67" alt="Xshell安装完成" data-canonical-src="https://cdn.sa.net/2023/12/18/U5mRjdeFt7iCDAl.png">
</p>
<p>输入名称跟邮箱来注册，之后点击提交<br>
<img src="https://camo.githubusercontent.com/eb688eca6caab181a3eced060d60c522e956d2fc8bd39b58f25f844cbdab4e52/68747470733a2f2f63646e2e73612e6e65742f323032332f31322f31382f6f705243386a62365647714e3459322e706e67" alt="Xshell注册" data-canonical-src="https://cdn.sa.net/2023/12/18/opRC8jb6VGqN4Y2.png">
</p>
<p>注册完成，点击确定<br>
<img src="https://camo.githubusercontent.com/d73ee85356fc215e30204753f78d6fa2c8c829ce7375e36aca0588e53f46f358/68747470733a2f2f63646e2e73612e6e65742f323032332f31322f31382f70466c344f54594857777263427a662e706e67" alt="Xshell注册完成" data-canonical-src="https://cdn.sa.net/2023/12/18/pFl4OTYHWwrcBzf.png">
</p>
<div class="markdown-heading"><h2 id="user-content-登录vps" class="heading-element">登录VPS</h2><a id="user-content-登录vps" class="anchor" aria-label="Permalink: 登录VPS" href="#登录vps"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>在 Xshell 新建一个会话。</p>
<img src="https://camo.githubusercontent.com/26bd642e6ca293dd8123272c4306e2a3e9e7bee21bb0afeb97649fe56b1c6463/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31322f32372f356332346630633864373866362e6a7067" alt="新建会话" data-canonical-src="https://i.loli.net/2018/12/27/5c24f0c8d78f6.jpg">
<p>主机写上你的 VPS IP 地址，端口写上 SSH 端口。</p>
<img src="https://camo.githubusercontent.com/f66106c919f7004b40b6fa8dfa01c1352739b6c84e46e4e0d5b2200cf20e6377/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313638343733353737362e706e67" alt="new" data-canonical-src="https://i.loli.net/2018/11/18/5bf1684735776.png">
<p>之后点击 用户身份验证，用户名：<code>root</code>，密码：你的 root 密码。然后点击确定</p>
<img src="https://camo.githubusercontent.com/5461f96782271ed0116bc64daf73e54a10e0761a5bf843c8ad7c55a55cd422b4/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313638343733376633632e706e67" alt="user-and-passwd" data-canonical-src="https://i.loli.net/2018/11/18/5bf1684737f3c.png">
<p>之后选择连接。</p>
<img src="https://camo.githubusercontent.com/256a0d939d2c84c03a50c8b9fdf5cad3a84fb1a19a0eadbcc40951cd0f12aa73/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313638343733396161622e706e67" alt="连接" data-canonical-src="https://i.loli.net/2018/11/18/5bf1684739aab.png">
<p>然后会提示SSH安全警告，选择，接受并保存。</p>
<img src="https://camo.githubusercontent.com/94b0b7704a1f41eac1a833f08b93a75e58f3ab1432c81282e746cd66feb88a80/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313566346230346337322e706e67" alt="SSH 安全警告" data-canonical-src="https://i.loli.net/2018/11/18/5bf15f4b04c72.png">
<p>这是登录成功后的界面</p>
<img src="https://camo.githubusercontent.com/644313713892e4d11b744f77710f2caccb1d601f45daa2da1865bab79d7ef81a/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313566346230636433332e706e67" alt="登陆成功" data-canonical-src="https://i.loli.net/2018/11/18/5bf15f4b0cd33.png">
<div class="markdown-heading"><h2 id="user-content-安装-v2ray" class="heading-element">安装 V2Ray</h2><a id="user-content-安装-v2ray" class="anchor" aria-label="Permalink: 安装 V2Ray" href="#安装-v2ray"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>输入下面命令回车，你可以复制过去，然后在 Xshell 界面按 Shift + Insert 即可粘贴，不能按 Ctrl + V 的。。</p>
<div><div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code class="language-bash">bash &lt;<span>(</span>wget -qO- -o- https://git.io/v2ray.sh<span>)</span></code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="bash <(wget -qO- -o- https://git.io/v2ray.sh)" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div></div>
<div class="markdown-heading"><h2 id="user-content-安装完成" class="heading-element">安装完成</h2><a id="user-content-安装完成" class="anchor" aria-label="Permalink: 安装完成" href="#安装完成"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>当你执行了上面的安装命令，并且没有错误提示的话，那么你就能看到类似下面的图片</p>
<img src="https://camo.githubusercontent.com/f0b343c8aa7fe2642f21090b2bc9fc6bc34e6e997cff0790565af344b0c6633f/68747470733a2f2f766970322e6c6f6c692e696f2f323032332f30352f31312f5745387155735a44677678545661642e706e67" alt="V2Ray 脚本安装完成" data-canonical-src="https://vip2.loli.io/2023/05/11/WE8qUsZDgvxTVad.png">
<p>脚本特意弄了一个时间显示，给反馈用来检测安装时间的…</p>
<p>理论上，绝大多数情况下 15秒内会安装完成</p>
<p>为方便你快速使用，脚本在安装完成后会自动创建一个 VMess-TCP 配置。</p>
<p>此时你可以复制 URL 到相关软件 (例如 v2rayN) 去测试一下是否正常使用。</p>
<p>如果无法正常使用，请尝试使用 <code>v2ray add ss</code> 添加一个 SS 来再测试一下</p>
<div class="markdown-heading"><h2 id="user-content-v2ray-管理面板" class="heading-element">V2Ray 管理面板</h2><a id="user-content-v2ray-管理面板" class="anchor" aria-label="Permalink: V2Ray 管理面板" href="#v2ray-管理面板"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>现在可以尝试一下输入 <code>v2ray</code> 回车，即可管理 V2Ray</p>
<img src="https://camo.githubusercontent.com/3f026886ba28d45465d09ca30e1b97ee843f5d9ecb338b109665cef733dcdc40/68747470733a2f2f766970322e6c6f6c692e696f2f323032332f30352f31312f69724b434a424f524555327864795a2e706e67" alt="V2Ray 脚本管理面板" data-canonical-src="https://vip2.loli.io/2023/05/11/irKCJBOREU2xdyZ.png">
<p>提示，如果你不想执行任何功能，直接按 Enter 回车退出即可。</p>
<div class="markdown-heading"><h2 id="user-content-无法使用" class="heading-element">无法使用</h2><a id="user-content-无法使用" class="anchor" aria-label="Permalink: 无法使用" href="#无法使用"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>无法使用一般都是两种情况，一是无法连接上端口，二是客户端内核支持有问题。</p>
<p>如果你的 VPS 有外部防火墙，请确保你已经开放了端口</p>
<p>测试端口是否能连接上：</p>
<p>打开：<a href="https://tcp.ping.pe/" rel="nofollow">https://tcp.ping.pe/</a></p>
<p>写上你的 VPS IP 跟端口；内容为 ip:端口，示例：<code>1.1.1.1:443</code>，然后点击 <code>Go</code>；或者直接回车</p>
<p>如果显示 successful；证明端口能连接；如果显示 failed；那是无法连接上端口。</p>
<p>提醒，你可以使用 <code>v2ray ip</code> 查看 VPS IP。</p>
<p>关闭防火墙，执行如下命令：</p>
<p><code>systemctl stop firewalld; systemctl disable firewalld; ufw disable</code></p>
<p>关闭防火墙之后再测试一下端口是否通，如果不通，你可能还有外部防火墙没关，<strong>必须要能连接上端口才能正常使用</strong>。</p>
<p>如果能连接上端口，那就继续</p>
<p>使用 <code>v2ray add ss</code> 添加一个 SS 看看能不能正常使用，如果正常使用，证明运行没有问题。</p>
<p>提醒，默认安装的 V2Ray 内核为最新版本</p>
<p>如果无法使用，可能是你客户端的内核太旧</p>
<p>请尝试使用不同的客户端进行测试；比如 v2rayN；v2rayNG 等</p>
<p>请尝试设置 VMessAEAD，某些客户端会有相关选项</p>
<p>某些客户端得把 额外id(alterid) 填写为 0；比如垃圾苹果那边的东西</p>
<p>解决方案一，请尝试将服务器端的内核版本降级</p>
<p>使用 <code>v2ray update core 4.45.2</code> 降级即可</p>
<p>解决方案二，升级客户端内核</p>
<blockquote>
<p>备注，请尽量将客户端内核和服务器端内核保持一致！<strong>内核版本低于 5 可能会出现莫名其妙的问题</strong></p>
</blockquote>
<div class="markdown-heading"><h2 id="user-content-快速入门" class="heading-element">快速入门</h2><a id="user-content-快速入门" class="anchor" aria-label="Permalink: 快速入门" href="#快速入门"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>本人的 V2Ray 脚本简化了很多流程，例如我们常用的是 (添加、更改、查看、删除) 配置，以下内容让你可以快速掌握使用</p>
<p>添加配置：</p>
<ul>
<li><p><code>v2ray add</code> -&gt; 添加配置</p></li>
<li><p><code>v2ray add ss</code> -&gt; 添加一个 Shadowsocks 配置</p></li>
<li><p><code>v2ray add tcp</code> -&gt; 添加一个 VMess-TCP 配置</p></li>
<li><p><code>v2ray add kcpd</code> -&gt; 添加一个 VMess-mKCP-dynamic-port 动态端口配置</p></li>
</ul>
<p>备注，使用 <code>v2ray add</code> 添加配置的时候，仅 *TLS 相关协议配置必须提供域名，其他均可自动化处理。</p>
<p>如需查看更多 add 参数用法，请查看 V2Ray 脚本说明</p>
<p>–</p>
<p>更改配置：</p>
<ul>
<li><p><code>v2ray change</code> -&gt; 更改配置</p></li>
<li><p><code>v2ray change tcp</code> -&gt; 更改 TCP 相关配置</p></li>
<li><p><code>v2ray change tcp port auto</code> -&gt; 更改 TCP 相关配置的端口，端口使用自动创建，也可以使用 <code>v2ray port tcp auto</code></p></li>
<li><p><code>v2ray change kcp id auto</code> -&gt; 更改 mKCP 相关配置的 UUID，UUID 使用自动创建，也可以使用 <code>v2ray id tcp auto</code></p></li>
</ul>
<p>如需查看更多 change 参数用法，请查看 V2Ray 脚本说明</p>
<p>–</p>
<p>查看配置：</p>
<ul>
<li><p><code>v2ray info</code> -&gt; 查看配置</p></li>
<li><p><code>v2ray info tcp</code> -&gt; 查看 TCP 相关配置</p></li>
<li><p><code>v2ray info kcp</code> -&gt; 查看 kcp 相关配置</p></li>
</ul>
<p>–</p>
<p>删除配置：</p>
<ul>
<li><p><code>v2ray del</code> -&gt; 删除配置</p></li>
<li><p><code>v2ray del kcp</code> -&gt; 删除 KCP 相关配置</p></li>
<li><p><code>v2ray del tcp</code> -&gt; 删除 TCP 相关配置</p></li>
</ul>
<p><strong>提醒，谨慎使用 del 参数</strong></p>
<p>–</p>
<p>非常棒！你已经掌握最常用的功能 (添加、更改、查看、删除)</p>
<p>add / change / info / del ： 添加、更改、查看、删除</p>
<p>对于绝大多数用户来说</p>
<p>使用 <code>v2ray add</code> 添加配置，使用 <code>v2ray change</code> <code>v2ray info</code> <code>v2ray del</code> 来 (更改、查看、删除) 配置即可。</p>
<blockquote>
<p>提醒，如果只匹配到一个配置时则自动选择该配置，否则将显示匹配到的配置列表，要求选择其中一个配置</p>
</blockquote>
<div class="markdown-heading"><h2 id="user-content-打开-bbr-优化" class="heading-element">打开 BBR 优化</h2><a id="user-content-打开-bbr-优化" class="anchor" aria-label="Permalink: 打开 BBR 优化" href="#打开-bbr-优化"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>使用：<code>v2ray bbr</code> 便会自动打开 BBR 优化了！非常简单方便</p>
<div class="markdown-heading"><h2 id="user-content-mkcp" class="heading-element">mKCP</h2><a id="user-content-mkcp" class="anchor" aria-label="Permalink: mKCP" href="#mkcp"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>mKCP 这个东西其实就是 KCP 协议，反正你知道是能提速的就行，但是不保证都能提速，还能避免 TCP 阻断</p>
<p>使用方法：服务器输入 <code>v2ray add kcp</code> 回车，即可</p>
<p>备注：由于 UDP 的原因也许会被运营商 Qos，这是无解的。</p>
<p>还有就是使用 mKCP 会花费更多流量，请注意！</p>
<div class="markdown-heading"><h2 id="user-content-动态端口" class="heading-element">动态端口</h2><a id="user-content-动态端口" class="anchor" aria-label="Permalink: 动态端口" href="#动态端口"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>听说使用动态端口可能会对 ISP 封锁端口有点帮助作用。。</p>
<p>使用方法：服务器输入 <code>v2ray add kcpd</code> 回车，即可</p>
<p>也可以使用 <code>v2ray add tcpd</code></p>
<div class="markdown-heading"><h2 id="user-content-vmess-ws-tls" class="heading-element">VMess-WS-TLS</h2><a id="user-content-vmess-ws-tls" class="anchor" aria-label="Permalink: VMess-WS-TLS" href="#vmess-ws-tls"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>实现 VMess-WS-TLS 超级无敌简单，前提是要拥有一个能正常解析的域名 (并且知道怎么解析域名)</p>
<p>服务器输入 <code>v2ray add ws</code> 回车，输入域名，搞定。</p>
<div class="markdown-heading"><h2 id="user-content-vless-h2-tls" class="heading-element">VLESS-H2-TLS</h2><a id="user-content-vless-h2-tls" class="anchor" aria-label="Permalink: VLESS-H2-TLS" href="#vless-h2-tls"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>实现 VLESS-H2-TLS 超级无敌简单，前提是要拥有一个能正常解析的域名 (并且知道怎么解析域名)</p>
<p>服务器输入 <code>v2ray add vh2</code> 回车，输入域名，搞定。</p>
<p>备注，VLESS-H2-TLS 相比 VMess-WS-TLS，在浏览网页时有一些优势，速度是差不多的啦</p>
<div class="markdown-heading"><h2 id="user-content-trojan-grpc-tls" class="heading-element">Trojan-gRPC-TLS</h2><a id="user-content-trojan-grpc-tls" class="anchor" aria-label="Permalink: Trojan-gRPC-TLS" href="#trojan-grpc-tls"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>实现 Trojan-gRPC-TLS 超级无敌简单，前提是要拥有一个能正常解析的域名 (并且知道怎么解析域名)</p>
<p>服务器输入 <code>v2ray add tgrpc</code> 回车，输入域名，搞定。</p>
<p>和其他 *TLS 配置的速度差异？有人说快，有人说慢，你自己对比吧</p>
<div class="markdown-heading"><h2 id="user-content-哪个传输协议好" class="heading-element">哪个传输协议好？</h2><a id="user-content-哪个传输协议好" class="anchor" aria-label="Permalink: 哪个传输协议好？" href="#哪个传输协议好"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>心中无杂念，用 TCP</p>
<p>ISP 常作怪，用 动态端口</p>
<p>VPS速度不好，用 mKCP</p>
<p>处子之身，用 *TLS</p>
<div class="markdown-heading"><h2 id="user-content-v2ray-脚本说明" class="heading-element">V2Ray 脚本说明</h2><a id="user-content-v2ray-脚本说明" class="anchor" aria-label="Permalink: V2Ray 脚本说明" href="#v2ray-脚本说明"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>请看：<a href="https://github.com/233boy/v2ray/wiki/V2Ray%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85%E8%84%9A%E6%9C%AC">V2Ray一键安装脚本</a></p>
<p>哎呀，虽然脚本很好用，但是为了你能更加了解掌握各种使用技巧，还是建议看一虾吧！</p>
<div class="markdown-heading"><h2 id="user-content-v2ray-脚本帮助" class="heading-element">V2Ray 脚本帮助</h2><a id="user-content-v2ray-脚本帮助" class="anchor" aria-label="Permalink: V2Ray 脚本帮助" href="#v2ray-脚本帮助"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>使用：<code>v2ray help</code></p>
<div class="markdown-heading"><h2 id="user-content-反馈问题" class="heading-element">反馈问题</h2><a id="user-content-反馈问题" class="anchor" aria-label="Permalink: 反馈问题" href="#反馈问题"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>Telegram 群组：<a href="https://t.me/tg233boy" rel="nofollow">https://t.me/tg233boy</a></p>
<p>Github 反馈：<a href="https://github.com/233boy/v2ray/issues">https://github.com/233boy/v2ray/issues</a></p>
<div class="markdown-heading"><h2 id="user-content-分享" class="heading-element">分享</h2><a id="user-content-分享" class="anchor" aria-label="Permalink: 分享" href="#分享"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>如果这篇文章对你帮助的话，记得分享给你的小伙伴们哦！</p>
<div class="markdown-heading"><h2 id="user-content-机场备用" class="heading-element">机场备用</h2><a id="user-content-机场备用" class="anchor" aria-label="Permalink: 机场备用" href="#机场备用"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>为防止自建节点不可用，可考虑购买一个机场作为备用方案，以防止失联</p>
<p>机场推荐： <a href="https://justmysocks.xyz/justmysocks-v2ray/" rel="nofollow">Just My Socks</a></p>
<p><a href="https://justmysocks.xyz/justmysocks-v2ray/" rel="nofollow">Just My Socks</a> 是搬瓦工提供的服务，不怕跑路，非国人商家，无须担心 IP 被墙问题。</p>
<p>购买教程：<a href="https://justmysocks.xyz/justmysocks-v2ray/" rel="nofollow">Just My Socks 购买及使用</a></p>
<div class="markdown-heading"><h2 id="user-content-其他" class="heading-element">其他</h2><a id="user-content-其他" class="anchor" aria-label="Permalink: 其他" href="#其他"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>请勿违反国家法律法规，否则后果自负！</p>
<p>低调低调低调。</p>
<div class="markdown-heading"><h2 id="user-content-结束" class="heading-element">结束</h2><a id="user-content-结束" class="anchor" aria-label="Permalink: 结束" href="#结束"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>我有写少了什么吗？我这种小小白萌新看了这教程都觉得很明白了啊。</p>
<p>一次不会，那么就两次，还是不会，那就再来一次。可还是不会啊？大佬请收下我的膝盖。</p>
</div>

              </div>

              <div id="wiki-footer" class="mt-5 mb-0 wiki-footer gollum-markdown-content">
                <div class="Box Box--condensed color-bg-subtle color-shadow-small">
                  <div class="Box-body  markdown-body">
                    <p><a href="https://github.com/233boy/v2ray/wiki">返回主页</a></p>

                  </div>
                </div>
              </div>
          </div>
</div>