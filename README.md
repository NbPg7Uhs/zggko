# Resource Central

Resource Central 是一个面向全栈开发者和技术决策者的外链资源聚合平台。该项目不存储任何实际数据或文件，仅提供高质量技术站点的结构化导航与摘要索引。目标用户包括需要跟踪前端生态动态的工程师、评估第三方服务与库的技术负责人，以及希望快速定位特定领域（法律技术、企业建站、UI 组件库）在线工具的调研者。Resource Central 通过单一入口解决分散收藏与重复检索的问题。

## 功能概览

- **按域名与主题自动分组**：将外部链接依据域名特征与内容类型归入预定义分类，减少手动整理成本。
- **只读外链中继**：所有资源均为外部 URL，项目本身不托管任何静态资源或用户数据，符合最低权限安全原则。
- **结构化摘要生成**：为每个收录站点提供简短技术描述（服务类型、技术栈标识、典型用户群体）。
- **批次版本追踪**：当前版本为第 52/79 批资源快照，支持按批次回滚查看链接集合变化。
- **依赖无关的零配置运行**：仅通过 Markdown 与静态站点生成器配合使用，无需数据库或后端运行时。
- **多场景入口适配**：提供 CLI 快速跳转命令（`rc goto <domain>`）与 HTML 目录页两种访问形态。
- **健康检查标签**：每个链接附带最近可达性测试时间戳与响应状态码（基于每周定时任务结果嵌入 README）。
- **法律合规声明**：明确标识所有内容为外部引用，符合 DMCA 安全港原则。

## 应用场景

1. **技术选型调研**：技术负责人需要快速比较 Vue 生态相关工具站（如组件库集合 bestofvue.com）时，可通过 Resource Central 的预分类直接访问，避免遗漏小众但高质量的站点。
2. **法律科技内容聚合**：法律实务工作者或法律科技开发者需要查找律师门户、案例数据库或法规分析工具时，可借助本项目的 `law-tech` 分组直达 tanchenglvshi.com 等专业站点。
3. **企业服务供应商初筛**：企业 IT 采购人员在评估企业建站或托管服务商时，利用 Resource Central 的 `enterprise-hosting` 分类（如 zjg-hf.com）快速获取候选列表，并结合健康检查标签过滤不可用服务。
4. **娱乐与边缘内容索引**：前端开发者在工作间隙探索非技术类但技术驱动的娱乐网站（如 allaroundamusements.net），通过本项目的 `misc` 分组实现安全跳转，避免直接搜索引入恶意广告。
5. **开源项目外链白名单管理**：开源维护者在自己的项目中需要引用外部资源时，可参考 Resource Central 的批次结构与审核标准，建立自身的外链策略。

## 快速开始

以下操作假设您已安装 `git` 和任意 POSIX 兼容 shell（Linux/macOS/WSL）。

```bash
# 克隆仓库到本地
git clone https://github.com/resource-central/rc-batch-52.git
cd rc-batch-52

# 安装依赖（仅需 static site generator "ssg" 单文件）
curl -LO https://github.com/static-site-generator/cli/releases/download/v2.0/ssg
chmod +x ssg

# 运行开发服务器，默认端口 8080，输出索引 HTML 到 ./public/
./ssg --input ./links --output ./public --port 8080
```

生成后可通过浏览器访问 `http://localhost:8080` 查看外链目录页。

## 安装要求

| 依赖 | 必需 | 说明 |
| :--- | :--- | :--- |
| `git` (>=2.25) | 是 | 用于克隆仓库与获取批次标签 |
| `bash` (>=4.0) | 是 | 运行健康检查脚本 `health.sh` 依赖 |
| `curl` (>=7.68) | 是 | 执行外链可达性测试与状态码获取 |
| `ssg` (>=2.0) | 是 | 轻量静态站点生成器，将 `links/` 目录下的 Markdown 条目转换为 HTML |
| `jq` (>=1.6) | 否 | 若存在，健康检查脚本会生成 JSON 格式日志；缺失则降级为纯文本输出 |
| `cron` 或 `systemd-timer` | 否 | 用于自动每周更新外链健康状态标签，非核心运行必需 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
| :--- | :--- | :--- |
| 用户指南 | `docs/usage.md` | 如何使用 CLI 跳转命令、如何理解外链分组规则以及健康标签的含义。 |
| 批次维护手册 | `docs/batch-lifecycle.md` | 新批次（如第 53/79 批）如何添加链接、如何更新健康检查结果以及版本号递增策略。 |
| 安全与法律 | `docs/legal.md` | Resource Central 为何不存储缓存或快照、DMCA 处理流程以及商标使用的有限引用原则。 |
| 贡献者指南 | `CONTRIBUTING.md` (根目录) | 提交新外链的审核标准（可访问性、内容原创性、避免 affiliate 链接）、PR 模板和标签规范。 |

## 资源列表

### 法律与律师相关
- [lvbdh.com](http://lvbdh.com) - 律师导航站，聚合国内律师个人主页与律所黄页信息。
- [tanchenglvshi.com](http://tanchenglvshi.com) - 个人律师品牌站点，提供民商法律实务文章与联系方式。

### 企业建站与托管服务
- [zjg-hf.com](http://zjg-hf.com) - 企业级网站建设与虚拟主机服务商，面向中小型企业。

### 前端与 Vue 生态
- [bestofvue.com](http://bestofvue.com) - Vue 社区精选资源库，分类展示 UI 库、状态管理工具与启动模版。

### 娱乐与综合资讯
- [allaroundamusements.net](http://allaroundamusements.net) - 现场娱乐活动预订平台，专注魔术、喜剧等表演艺术服务。

## 项目结构

```
.
├── links/                        # 核心外链存储目录，每个域名一个 .md 文件
│   ├── law/                      # 法律科技分组
│   │   ├── lvbdh.com.md          # 包含摘要、健康标签、批次号（52/79）
│   │   └── tanchenglvshi.com.md  # 上次验证: 2026-05-27 200 OK
│   ├── enterprise/               # 企业服务分组
│   │   └── zjg-hf.com.md         # 备注: SSL 证书有效期至 2027-01
│   ├── frontend/                 # 前端技术分组
│   │   └── bestofvue.com.md      # 标签: vue3, ecosystem, curated
│   └── misc/                     # 未归类的其他主题
│       └── allaroundamusements.net.md
├── scripts/
│   ├── health.sh                 # 批量 curl 各域名，更新 .md 内的状态标签
│   └── batch-rotate.sh           # 生成新批次骨架，递增批次计数器
├── templates/                    # ssg 使用的 HTML 模板
│   ├── index.gohtml              # 首页分组表格布局
│   └── detail.gohtml             # 单个链接详情视图
├── public/                       # 生成的静态站点目录（gitignore）
├── docs/                         # 详细文档（用户手册、批次维护、法律说明）
│   ├── usage.md
│   ├── batch-lifecycle.md
│   └── legal.md
├── CONTRIBUTING.md               # 贡献指南（外链提交规范、PR 测试要求）
└── README.md                     # 本文件
```

## 贡献指南

1. **提交新外链**：在 `links/` 对应子目录下创建 `<domain>.md` 文件，必须包含字段 `domain`、`group`、`description`、`batch`。确保 URL 不包含跟踪参数或 referral 代码。
2. **运行本地验证**：执行 `./scripts/health.sh --new` 仅测试新添加的域名，返回 2xx 或 3xx 状态码方可提交。若返回 4xx/5xx 或超时，需附加说明理由。
3. **更新批次索引**：若您贡献的内容属于下一批次（当前为 52/79），请先在 `docs/batch-lifecycle.md` 中按照“新批次流程”递增版本号，并运行 `./scripts/batch-rotate.sh 53` 生成新分支。
4. **发起 Pull Request**：PR 标题格式为 `feat(batch-53): add example.com`。描述中附上健康检查日志片段（至少包含状态码与响应时间）。等待至少一名维护者审核。
5. **签署开发者原创声明**：首次贡献者在 PR 评论中粘贴 `I confirm that I have no financial or exclusive relationship with any submitted domain.`。

## 常见问题

**Q1：Resource Central 是否存储任何被链接站点的内容或生成缩略图？**  
A：不存储。所有外部资源仅在运行时通过用户代理直接访问。本项目不维护缓存、快照、PDF 转换或屏幕截图。健康检查仅记录 HTTP 状态码与时间戳，不记录响应体。若需要离线存档，请自行使用 `wget --mirror`。

**Q2：我发现某个收录的链接已经失效（404 或连接拒绝），如何报告？**  
A：请在 GitHub Issues 中选择 `Broken Link` 模板，提供域名与您本地执行 `curl -I <url>` 的完整输出。维护者会在 5 个工作日内运行健康脚本复核。若确认失效，将从当前批次移除，并在下一批次发布说明中列为“已淘汰链接”。

**Q3：为什么某些分组内的链接数量极少（例如法律组只有 2 个）？**  
A：Resource Central 采用“精选而非爬取”策略。每个外链需经过人工审核，要求内容原创性高、无恶意弹窗、无显著的 affiliate 营销。低数量意味着该领域通过审核的站点较少，鼓励贡献者按照贡献指南提交高质量候选。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-27 00:54:11
