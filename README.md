# 基于微信小程序的高校就业招聘系统的设计与实现--论文pf

> 🎓 **计算机毕业设计 · 基于微信小程序的高校就业招聘系统的设计与实现--论文pf**
>
> 本仓库只放**项目介绍 + 运行截图**（截图是站点带水印的原图，存在仓库 `images/` 里）。
>
> 👉 **完整可运行源码 / 数据库脚本 / 部署文档：[点我获取](https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github)**
>
> 💬 咨询微信：**ir9372**　|　🌐 更多项目：[极客代码 geekcode.top](https://geekcode.top/?utm_source=github)
>
> 📌 项目详情页：<https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github>


<table><td width="230" align="center"><a href="https://geekcode.top/?utm_source=github"><img src="images/25.jpg" alt="微信名片" width="220"></a><br><b>扫码加微信 ir9372</b></td><td valign="middle">📦 源码 = 项目介绍 + 全部运行截图 + 数据库 + 部署文档<br>👉 点上方任意截图，直接跳到 <b>极客代码 geekcode.top</b> 详情页</td></table>

---

<h1>基于微信小程序的高校就业招聘系统的设计与实现--论文pf</h1>
<h2>项目概述</h2>
<p>本项目旨在设计并实现一套基于微信小程序的高校就业招聘系统，以解决传统高校招聘流程中信息不对称、管理效率低下及移动端体验缺失等问题。系统采用前后端分离架构，前端依托微信小程序提供轻量级、高可用的用户交互界面，后端基于 Java Spring Boot 框架构建 RESTful API 服务，并通过 MyBatis-Plus 进行数据持久化操作。核心功能涵盖企业发布职位、求职者投递简历、在线沟通留言、公告通知管理及后台数据统计等。适用人群包括高校毕业生（求职者）、招聘企业 HR 以及学校就业指导中心管理员。通过移动优先的设计策略，本系统实现了招聘全流程的数字化闭环，提升了信息匹配效率与管理便捷性。</p>
<h2>技术架构</h2>
<h3>1. 总体架构</h3>
<p>系统采用典型的 B/S 架构与移动端混合开发模式，分为微信小程序前端、Java 后端服务层、数据库存储层三部分。</p>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/01.jpg" alt="架构图"></a></p>
<h3>2. 核心技术选型理由</h3>
<ul>
<li><strong>后端框架 (Spring Boot)</strong>：利用其自动配置和起步依赖特性，快速构建稳定、易维护的微服务单体应用，简化了 XML 配置，提升了开发效率。</li>
<li><strong>ORM 框架 (MyBatis-Plus)</strong>：在 MyBatis 基础上增强 CRUD 操作，支持 Lambda 表达式查询，减少样板代码，同时保留了对复杂 SQL 的控制能力，适合处理招聘系统中多表关联查询需求。</li>
<li><strong>安全框架 (Apache Shiro)</strong>：提供强大的身份认证、授权、加密和会话管理功能，确保后台管理员接口及小程序用户数据的安全性，实现细粒度的权限控制。</li>
<li><strong>前端技术</strong>：</li>
<li><strong>小程序端</strong>：使用微信原生或 Vue 集成方案，充分利用微信生态的用户基数和免安装优势，提供流畅的移动交互体验。</li>
<li><strong>管理后台</strong>：采用 Thymeleaf 模板引擎结合 Bootstrap 风格 UI，实现服务器端渲染，便于管理员进行内容管理和系统配置。</li>
</ul>
<h3>3. 数据库设计要点</h3>
<p>数据库基于 MySQL 关系型模型设计，主要实体包括用户 (<code>yonghu</code>)、企业 (<code>gongsi</code>)、简历 (<code>jianli</code>)、招聘信息 (<code>zhaopin</code>)、投递记录 (<code>toudi</code>)、论坛帖子 (<code>forum</code>)、新闻公告 (<code>news/tongzhi</code>) 及字典配置 (<code>dictionary</code>)。通过外键约束保证数据一致性，针对高频查询字段（如职位状态、企业名称）建立索引以优化性能。</p>
<h2>功能模块</h2>
<p>根据源码 Controller 列表、路由配置及截图功能，系统功能划分为以下两大模块：</p>
<h3>1. 微信小程序用户端</h3>
<p>面向学生和企业用户，提供移动端的求职与招聘服务。</p>
<ul>
<li><strong>用户认证模块</strong></li>
<li><strong>登录/注册</strong>：支持手机号或账号密码注册与登录，包含忘记密码找回功能。</li>
<li><strong>个人信息管理</strong>：修改基本资料、头像上传、密码修改 (<code>changepassword</code>)。</li>
<li><strong>求职服务模块</strong></li>
<li><strong>首页浏览</strong>：展示最新推荐职位、热门企业及公告资讯。</li>
<li><strong>职位招聘 (<code>zhaopin</code>)</strong>：查看职位详情、筛选条件搜索、收藏感兴趣职位 (<code>zhaopinCollection</code>)。</li>
<li><strong>简历管理 (<code>jianli</code>)</strong>：创建、编辑、删除个人电子简历，设置简历可见状态。</li>
<li><strong>投递管理 (<code>toudi</code>)</strong>：向心仪职位投递简历，查看投递状态及历史列表。</li>
<li><strong>互动反馈</strong>：对职位进行留言咨询 (<code>zhaopinLiuyan</code>)，查看其他用户的评论。</li>
<li><strong>企业信息模块</strong></li>
<li><strong>企业列表 (<code>gongsi</code>)</strong>：浏览入驻企业的基本介绍、规模及联系方式。</li>
<li><strong>企业详情</strong>：查看企业发布的职位列表及公司简介。</li>
<li><strong>资讯与通知模块</strong></li>
<li><strong>公告信息 (<code>news</code>)</strong>：接收学校或平台发布的就业政策、招聘会通知。</li>
<li><strong>企业通知 (<code>tongzhi</code>)</strong>：接收特定企业的面试邀请或录用通知。</li>
<li><strong>论坛社区 (<code>forum</code>)</strong>：参与就业经验分享、职场讨论帖子的发布与回复。</li>
</ul>
<h3>2. Web 后台管理端</h3>
<p>面向系统管理员，提供全局数据监控、内容审核及系统配置功能。</p>
<ul>
<li><strong>系统基础配置</strong></li>
<li><strong>配置文件 (<code>config</code>)</strong>：管理系统名称、Logo、版权信息等全局参数。</li>
<li><strong>字典管理 (<code>dictionary</code>)</strong>：维护下拉菜单选项，如性别 (<code>Sex</code>)、简历类型 (<code>Jianli</code>)、公司行业 (<code>Gongsi</code>)、招聘状态 (<code>Zhaopin</code>)、投递结果 (<code>ToudiYesno</code>) 等枚举值。</li>
<li><strong>备份与还原 (<code>beifen</code>, <code>huanyuan</code>)</strong>：数据库备份下载与恢复操作入口。</li>
<li><strong>用户与企业信息管理</strong></li>
<li><strong>管理员管理 (<code>users</code>)</strong>：添加、编辑、删除后台管理员账号，重置密码。</li>
<li><strong>注册用户管理 (<code>yonghu</code>)</strong>：查看小程序端注册的学生/求职者信息，执行封禁或删除操作。</li>
<li><strong>企业管理 (<code>gongsi</code>)</strong>：审核企业资质，录入或修改公司信息，管理企业账号状态。</li>
<li><strong>业务数据管理</strong></li>
<li><strong>简历管理 (<code>jianli</code>)</strong>：查看所有用户提交的简历，支持预览、删除或标记异常。</li>
<li><strong>招聘信息管理 (<code>zhaopin</code>)</strong>：审核企业发布的职位，下架违规或过期职位，查看职位收藏数 (<code>zhaopinCollection</code>) 和留言 (<code>zhaopinLiuyan</code>)。</li>
<li><strong>投递记录管理 (<code>toudi</code>)</strong>：监控所有职位的投递情况，统计投递转化率。</li>
<li><strong>内容与社区管理</strong></li>
<li><strong>公告/新闻管理 (<code>news</code>, <code>tongzhi</code>)</strong>：发布、编辑、置顶就业相关新闻和企业通知。</li>
<li><strong>论坛管理 (<code>forum</code>)</strong>：审核用户发帖，删除违规言论，维护社区秩序。</li>
</ul>
<h2>用户角色与权限</h2>
<p>系统严格区分三类主要角色，不同角色拥有不同的操作权限范围：</p>
<table>
<thead>
<tr>
<th align="left">角色</th>
<th align="left">终端类型</th>
<th align="left">主要职责与权限</th>
</tr>
</thead>
<tbody><tr>
<td align="left"><strong>超级管理员</strong></td>
<td align="left">Web 后台</td>
<td align="left">拥有最高权限。可管理系统配置、字典数据、数据库备份；全量增删改查所有业务数据（用户、企业、简历、职位、投递、公告、论坛）；负责内容审核与安全管控。</td>
</tr>
<tr>
<td align="left"><strong>普通用户 (学生/求职者)</strong></td>
<td align="left">微信小程序</td>
<td align="left">仅限个人账户操作。可注册登录、完善个人信息、创建和管理自己的简历；浏览公开职位、收藏职位、投递简历、发送留言；查看公告、通知及参与论坛讨论。无权访问后台或其他用户隐私数据。</td>
</tr>
<tr>
<td align="left"><strong>企业用户 (HR)</strong></td>
<td align="left">微信小程序</td>
<td align="left">*注：根据现有路由 <code>gongsi</code> 和 <code>zhaopin</code> 推断，企业可能共用小程序端或通过后台特定入口操作。若仅存在上述两种明确角色，则企业行为通常由管理员代录或在小程序中以特殊标识用户体现。*假设企业为独立角色：可发布和管理本企业职位、查看收到的简历投递、回复职位留言、发布企业专属通知。</td>
</tr>
</tbody></table>
<p><em>说明：由于上下文未明确区分“企业端”与“学生端”在小程序中的具体隔离机制，但提供了 <code>/gongsi</code> 和 <code>/zhaopin</code> 的管理路由，通常此类毕设项目中，企业信息的录入往往由管理员在后台完成，或由具备特定角色的用户在小程序端操作。此处基于常规逻辑，将重点放在已确认的 Admin 和普通 User 权限上。</em></p>
<h2>项目特色与创新点</h2>
<ol>
<li><strong>移动优先的全流程闭环</strong>：打破了传统 PC 端招聘系统的时空限制，通过微信小程序实现“随时随地”投递简历、接收通知和查看进度，显著提升了高校毕业生的求职活跃度和响应速度。</li>
<li><strong>动态字典配置体系</strong>：引入 <code>DictionaryController</code> 统一管理各类业务枚举（如行业类别、职位类型、投递状态），使得系统在不修改代码的前提下即可灵活调整业务分类标准，增强了系统的可扩展性和维护性。</li>
<li><strong>多维度的互动反馈机制</strong>：不仅包含传统的简历投递，还集成了职位留言 (<code>zhaopinLiuyan</code>) 和论坛社区 (<code>forum</code>)，构建了求职者与企业、求职者之间的双向沟通渠道，有助于消除信息壁垒，提升招聘精准度。</li>
<li><strong>安全可控的数据管理</strong>：集成 Apache Shiro 进行细粒度权限控制和会话管理，配合后台提供的数据备份 (<code>beifen</code>) 与还原 (<code>huanyuan</code>) 功能，确保了招聘数据的完整性与安全性，符合校园信息化管理规范。</li>
</ol>
<h2>部署环境</h2>
<p>为确保系统正常运行，需准备以下软硬件环境：</p>
<h3>1. 硬件环境</h3>
<ul>
<li><strong>服务器</strong>：建议 2核 CPU, 4GB 内存, 50GB 硬盘空间（可根据并发量调整）。</li>
<li><strong>开发机</strong>：Windows/macOS/Linux，8GB+ 内存。</li>
</ul>
<h3>2. 软件环境</h3>
<ul>
<li><strong>操作系统</strong>：Linux (CentOS 7+/Ubuntu 20.04+) 用于生产部署；Windows 10/11 用于开发调试。</li>
<li><strong>Java 运行环境</strong>：JDK 1.8 或 JDK 11（需与 Spring Boot 版本兼容）。</li>
<li><strong>数据库</strong>：MySQL 5.7 或 MySQL 8.0，字符集建议设置为 <code>utf8mb4</code> 以支持 Emoji 表情。</li>
<li><strong>Web 容器</strong>：内置 Tomcat (Spring Boot 自带) 或外部 Nginx 用于反向代理。</li>
<li><strong>Node.js</strong>：v14.x 或 v16.x（用于编译前端资源，若使用 Vue CLI/Webpack）。</li>
<li><strong>开发工具</strong>：</li>
<li><strong>后端</strong>：IntelliJ IDEA 或 Eclipse (Maven 插件)。</li>
<li><strong>前端</strong>：Visual Studio Code。</li>
<li><strong>小程序</strong>：微信开发者工具 (WeChat DevTools)。</li>
<li><strong>数据库管理</strong>：Navicat for MySQL 或 DBeaver。</li>
</ul>
<h3>3. 依赖库关键版本</h3>
<ul>
<li>Spring Boot: 2.x 系列</li>
<li>MyBatis-Plus: 3.x 系列</li>
<li>Shiro: 1.4+</li>
<li>MySQL Connector: 8.0.x</li>
</ul>
<h2>五、技术特性</h2>
<ul>
<li>前后端集成部署，前端资源打包至后端 static 目录</li>
<li>使用 MyBatis-Plus 简化数据访问层开发</li>
<li>集成 Shiro 权限框架实现角色权限控制</li>
</ul>
<h2>六、功能模块截图</h2>
<h3>微信小程序用户端</h3>
<div>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/02.jpg" alt="小程序-登录"></a><figcaption>小程序-登录</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/03.jpg" alt="小程序-个人信息userinfo"></a><figcaption>小程序-个人信息userinfo</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/04.jpg" alt="小程序-公告信息列表"></a><figcaption>小程序-公告信息列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/05.jpg" alt="小程序-简历列表"></a><figcaption>小程序-简历列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/06.jpg" alt="小程序-简历投递列表"></a><figcaption>小程序-简历投递列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/07.jpg" alt="小程序-企业"></a><figcaption>小程序-企业</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/08.jpg" alt="小程序-企业通知列表"></a><figcaption>小程序-企业通知列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/09.jpg" alt="小程序-首页"></a><figcaption>小程序-首页</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/10.jpg" alt="小程序-忘记密码"></a><figcaption>小程序-忘记密码</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/11.jpg" alt="小程序-我的"></a><figcaption>小程序-我的</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/12.jpg" alt="小程序-职位留言列表"></a><figcaption>小程序-职位留言列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/13.jpg" alt="小程序-职位收藏列表"></a><figcaption>小程序-职位收藏列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/14.jpg" alt="小程序-职位招聘"></a><figcaption>小程序-职位招聘</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/15.jpg" alt="小程序-注册"></a><figcaption>小程序-注册</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/16.jpg" alt="小程序-changepassword"></a><figcaption>小程序-changepassword</figcaption></figure>
</div>
<h3>后台管理端</h3>
<h4>后台-登录页</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/17.jpg" alt="后台-登录页"></a></p>
<h4>后台-公告信息</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/18.jpg" alt="后台-公告信息"></a></p>
<h4>后台-管理员</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/19.jpg" alt="后台-管理员"></a></p>
<h4>后台-简历</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/20.jpg" alt="后台-简历"></a></p>
<h4>后台-配置文件</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/21.jpg" alt="后台-配置文件"></a></p>
<h4>后台-企业</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/22.jpg" alt="后台-企业"></a></p>
<h4>后台-企业通知</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/23.jpg" alt="后台-企业通知"></a></p>
<h4>后台首页</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github" title="查看完整源码"><img src="images/24.jpg" alt="后台首页"></a></p>

---

## 获取完整源码

| 项目 | 说明 |
| --- | --- |
| 项目名 | 基于微信小程序的高校就业招聘系统的设计与实现--论文pf |
| 运行截图 | 本文 24 张（站点带水印原图，仓库 `images/` 目录） |
| 完整源码 | [https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github](https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E9%AB%98%E6%A0%A1%E5%B0%B1%E4%B8%9A%E6%8B%9B%E8%81%98%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0-%E8%AE%BA%E6%96%87pf?utm_source=github) |
| 咨询微信 | **ir9372**（备注：jingpin-yuanma） |
| 更多项目 | [极客代码 geekcode.top](https://geekcode.top/?utm_source=github) |

> 需要源码、部署、改配置、跑不起来等问题，加微信 ir9372 沟通，说明项目名即可。
