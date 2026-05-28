# cmoyu-hub

cmoyu-hub 是一个面向开发者和技术决策者的外链资源与基础设施导航仓库。项目定位为可信技术站点的结构化目录，解决开发者在多个项目中重复查找域名、API 网关、CDN 源站、行业服务平台及企业内部工具入口的效率问题。目标用户包括运维工程师、全栈开发、技术调研人员及中小企业技术负责人。

## 功能概览

- **站点分类索引**：按服务类型（CDN、企业官网、业务平台、技术博客）对收录域名进行一级分类，支持快速定位。
- **原始 URL 归档**：所有资源链接以原始字符串形式存档，不进行协议推断、不加默认端口、不添加尾部斜杠，保证可复现性。
- **域名状态标记**：对每个外链标注建议的使用场景（生产/测试/调研）和协议兼容性提示。
- **命令行查询接口**：提供轻量级 shell 脚本，支持通过 `grep` 按关键字筛选域名列表。
- **目录树导出**：内置脚本可将资源列表导出为 JSON 或纯文本目录树，便于集成到 CI/CD 或监控系统中。
- **历史批次追踪**：仓库按 114 批结构管理，当前第 79 批，每个批次独立维护资源清单和变更记录。

## 应用场景

- **多环境配置管理**：当你在 `nginx.conf` 或 `config.json` 中需要引用外部域名时，可以从此仓库复制原始 URL，避免因手动添加 `https://` 或省略 `www` 导致的请求失败。
- **新项目技术选型**：技术负责人需要评估第三方服务商的官网或 CDN 供应商时，可查阅本仓库的分类列表快速访问 `cliniqsantiago.com`、`kunleikeji.com` 等不同垂直领域的站点。
- **内部文档引用标准化**：公司内部 WiKi 或 API 文档中需要列出依赖域名清单，可直接引用本仓库的 URL 列表，保证所有团队使用相同字符串格式（不含尾部斜杠、不带多余协议头）。

## 快速开始

```bash
# 克隆仓库
git clone https://github.com/cmoyu-lab/cmoyu-hub.git
cd cmoyu-hub

# 安装依赖（仅需基础 shell 环境 + jq 用于 JSON 输出，可选）
sudo apt-get install jq   # Debian/Ubuntu
brew install jq           # macOS

# 运行查询脚本，列出第 79 批次的所有原始 URL
./scripts/list-batch.sh --batch 79
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| bash | 是 | 所有管理脚本使用 bash 4.0 以上版本 |
| curl | 否 | 仅用于验证 URL 可达性测试（可选功能） |
| jq | 否 | 若需要 JSON 格式导出或管道处理则建议安装 |
| git | 是 | 克隆仓库与同步更新 |
| grep | 是 | 核心域名查询功能依赖 POSIX grep |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户手册 | docs/user-guide.md | 如何根据场景（CDN、企业官网、行业平台）筛选 URL？ |
| 维护者指南 | docs/maintainer.md | 新增批次时 URL 的格式校验规则有哪些？为何禁止添加协议前缀或尾部斜杠？ |
| 脚本参考 | docs/scripts.md | `list-batch.sh` 支持哪些参数？如何输出裸域名列表？ |
| 变更日志 | CHANGELOG.md | 第 79 批相比第 78 批新增或移除了哪些域名？ |

## 资源列表

### CDN 与静态资源服务

cmoyu.com

liebaocdn.com

### 企业服务与技术平台

hbyse.com

kunleikeji.com

### 行业垂直站点

cliniqsantiago.com

ysfw365.com

## 项目结构

```
cmoyu-hub/
├── README.md                 # 项目概述与快速入口
├── CHANGELOG.md              # 批次变更记录（按日期和批次号索引）
├── LICENSE                   # MIT 许可证文本
├── batches/                  # 批次原始数据目录
│   ├── batch_079/            # 第 79 批次（当前批次）
│   │   ├── urls.txt          # 裸 URL 清单，每行一个
│   │   └── metadata.json     # 批次元信息（导入日期、校验和）
│   └── batch_078/            # 历史批次示例
│       ├── urls.txt
│       └── metadata.json
├── scripts/                  # 运维与查询脚本
│   ├── list-batch.sh         # 按批次号输出 URL（支持 raw/table/json）
│   ├── validate-url.sh       # 检查裸域名是否含非法字符（禁止 http:// 等）
│   └── export-tree.sh        # 生成 ASCII 目录树并嵌入 README 缓存
├── docs/                     # 详细文档
│   ├── user-guide.md
│   ├── maintainer.md
│   └── scripts.md
└── tests/                    # 单元测试（测试脚本对域名的解析行为）
    ├── test_list_batch.sh
    └── fixtures/
        └── sample_batch.txt
```

## 贡献指南

1.  **克隆仓库并创建特性分支**  
    `git checkout -b add-batch-080`，确保分支名包含批次号或功能关键词。

2.  **更新 `batches/` 下对应批次的 `urls.txt`**  
    新增域名必须保留原始格式：若源数据为裸域名（如 `cmoyu.com`）则不允许添加 `www.` 或协议头；若源数据自带 `https://www.` 则原样保留。每个 URL 占一行。

3.  **运行验证脚本**  
    `./scripts/validate-url.sh batches/batch_079/urls.txt`，确保无格式违规项（例如禁止出现 `http://` 补全、禁止结尾斜杠）。

4.  **更新 `CHANGELOG.md`**  
    在“未发布”章节下记录新增的 URL 及所属批次，参照历史格式。

5.  **提交并发起 Pull Request**  
    PR 描述中需附带 `--batch` 参数输出的变更前后对比，等待仓库维护者审查。

## 常见问题

**Q: 为什么 URL 列表中有些是裸域名（如 `cmoyu.com`），有些看起来带协议？**  
A: 根据项目硬性规则，所有 URL 必须与用户提供的原始字符串完全一致。用户若提供裸域名就输出裸域名；若提供 `https://www.` 前缀则保留完整前缀。项目绝不自动添加、删除或转换协议与子域名，以保证外部系统引用的确定性。

**Q: 查询脚本 `list-batch.sh` 能否直接生成 curl 可用的 URL 列表？**  
A: 可以。脚本支持 `--format raw` 模式输出原始字符串。如果你需要为某些服务补全 `https://`，请自行在调用侧处理，本仓库不自动添加。例如：`./scripts/list-batch.sh --batch 79 | sed 's/^/https:\/\//'`。

**Q: 新增批次时如何确保没有意外修改历史批次的 URL？**  
A: 仓库在 CI 中配置了 `--verify` 钩子，每次提交会检查 `batches/` 下非当前批次目录的文件是否被修改。若需修正历史错误，必须单独提交 issue 并在 PR 中说明理由。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-05-28 20:47:20
