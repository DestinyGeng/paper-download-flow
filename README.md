# Paper Download Flow（论文下载流）

![进度看板](docs/preview.jpg)


按学校期刊分级标准自动筛选、定级、下载学术文献，并生成实时进度看板。

## 下载安装包

| 平台 | 文件 | 说明 |
|---|---|---|
| **macOS** | `PaperDownloadFlow-macOS.zip` | 解压后双击 `PaperDownloadFlow.app`，**无需安装 Python** |
| **Windows** | `PaperDownloadFlow-Windows.zip` | 解压后运行 `PaperDownloadFlow.exe`，**无需安装 Python** |
| **源码** | `PaperDownloadFlow-source.zip` | 任意平台，需自己装 Python + poppler |

下载地址：[Releases](https://github.com/DestinyGeng/paper-download-flow/releases)

> 安装包文件名不带版本号，版本号只标在 Release 标签上（当前版本见 Releases 页面）。

> 首次打开若被系统拦截：macOS 右键「打开」；Windows 点「更多信息 → 仍要运行」。

## 它解决什么问题

做文献综述时，你真正想要的是这三步：

1. **按学校标准筛文献**（A+/A/A-/B/C，剔除预警刊）；
2. **把能下的都下下来**（开放获取自动下，订阅库列清单）；
3. **知道现在下到哪了**（哪些成功、哪些还差）。

这个项目把这三步串成一条命令。

## 最近更新

- **进度窗口**：阶段标签 + 进度条 + 滚动日志 + 取消，不再「点了没反应」
- **输入记忆**：关键词、目录、年份、检索深度、下载上限、锚词全部记住
- **复合词提示**：实时标注单词/复合词，单词过多时提醒；三条固定模板
- **领域锚词**：按题目自定，标题不含任一锚词直接丢弃（知网与 OpenAlex 都生效）
- **新论文模式**：设置窗口一键清空知网缓存，旧题目不混进新清单
- **中文结果入库**：知网结果并入 `metadata.json`，生成 `中文检索结果.md`
- **需人工清单**：需要登录/验证码的条目录入 `待人工下载.md`
- **ScienceDirect 检索**：勾选后走浏览器登录态抓结果列表并入清单，期刊名取自页面结构化字段
- **登录状态检测**：一键检查知网 / SD / WoS / EBSCO 登录态，全未登录时阻止检索
- **跨源去重**：OpenAlex / SD / 知网统一按 DOI + 标题去重
- **C 级门槛**：C 级只有标题命中 ≥2 个检索词才保留
- 修复打包版点「开始检索」只会不停弹新窗口；下载改 4 路并发、单篇 15 秒超时

版本号与安装包见 [Releases](https://github.com/DestinyGeng/paper-download-flow/releases)。

## 核心功能

| 功能 | 说明 |
|---|---|
| **多源检索** | OpenAlex（英文）、CNKI（中文）、ScienceDirect（可选，需登录），支持多关键词 |
| **期刊定级** | 校定指南 > ablesci（JCR/中科院分区）> 索引；输出 A+/A/A-/B+/B/C |
| **主题相关性** | 主题词由你输入的查询自动生成（不再写死成配对交易）；可选领域锚词 `--anchor`，按单条查询分别打分 |
| **自动下载** | 4 路并发、单篇 15 秒超时；订阅库直链直接判「需人工」，不浪费等待 |
| **需人工清单** | 需要登录/验证码的条目输出 `待人工下载.md`，照链接手动下即可 |
| **实时进度窗口** | 阶段标签 + 进度条 + 滚动日志 + 取消；不再出现「点了没反应」 |
| **输入记忆** | 上次填的中英文关键词、目录、年份、检索深度、下载上限自动回填 |
| **可调规模** | 弹窗里选检索深度（5/10/20 页）与下载上限（50/100/300/500 篇），对应 `--pages` / `--target` |
| **手动下载守护** | 你在浏览器里点「PDF下载」，守护进程自动改名、校验、入库 |
| **实时看板** | 浏览器打开一个页面，刷新即更新，已下载打勾 |

## 快速开始

### 1. 环境与依赖

| 依赖 | 用途 | 是否必需 | 安装 |
|---|---|---|---|
| **Python 3.10+** | 运行全部脚本 | 必需 | `brew install python@3.12` |
| **tkinter** | 关键词输入弹窗 | 用 `run.py` 时必需 | `brew install python-tk@3.12` |
| **poppler**（`pdfinfo`）| 校验 PDF 结构 | 必需 | `brew install poppler` |
| **Chrome** | CNKI / 订阅库 / 看板下载 | 抓中文时必需 | 已安装即可 |

> `python-tk@3.12` 里的版本号要对应你的 Python 版本（`python3 --version` 查看）。

**检查是否齐全**

```bash
python3 --version
python3 -c "import tkinter; print('tkinter OK')"
which pdfinfo
which google-chrome || ls -d "/Applications/Google Chrome.app"
```

**一次性安装**

```bash
brew install poppler python-tk@3.12
```

常见报错：

| 报错 | 原因 | 解决 |
|---|---|---|
| `No module named '_tkinter'` | Python 没编 tkinter | `brew install python-tk@<版本>`，或换解释器 |
| `pdfinfo: command not found` | 没装 poppler | `brew install poppler` |

### Windows 用户

| 依赖 | 安装方式 |
|---|---|
| **Python 3.10+** | [python.org](https://www.python.org/downloads/) 安装包，**自带 tkinter**；安装时勾选 “Add Python to PATH” |
| **poppler** | 下载 [poppler-windows](https://github.com/oschwartz10612/poppler-windows/releases)，解压后把 `Library\bin` 加入系统 PATH |
| **Chrome** | 官网下载即可 |

检查（PowerShell）：

```powershell
python --version
python -c "import tkinter; print('tkinter OK')"
pdfinfo -v
```

> Windows 下 `~` 会解析成 `C:\Users\<你>`，脚本用的 `os.path.expanduser('~/Downloads')` 跨平台可用。

> **平台差异**：检索、下载、定级、看板、下载守护全部跨平台；只有“自动点击订阅库”（`cliclick` / `osascript`）是 macOS 专属。Windows 用户遇到订阅库文章时，直接在浏览器点「PDF下载」，其余流程照常。

### 2. 输出目录与年份

**图形界面**：在弹窗里直接填写或点「浏览…」选择，年份选「最近 3/5/10 年」。

**命令行**：用环境变量，或改 `scripts/config.py`：

```bash
export PAPER_OUT=~/my-papers    # PDF 与清单存放处
export PAPER_YEARS=5            # 最近 5 年；0 = 不限
```

> 环境变量优先于 `config.py` 里的默认值。

### 3. 期刊评级可自定义 ⭐### 3. 期刊评级可自定义 ⭐

`data/zuel-guide.json` 是**中南财经政法大学**的期刊分级标准（1605 条）。你可以：

**方案 A：改成自己学校的**

直接编辑 JSON，每条长这样：

```json
{
  "section": "中文 A+级期刊",
  "title": "中国社会科学",
  "cn": "11-1211/C",
  "level": "A+",
  "lang": "zh"
}
```

| 字段 | 说明 |
|---|---|
| `title` | 期刊名 |
| `cn` | ISSN 或 CN 号（中文刊）|
| `level` | A+ / A / A- / B / C |
| `lang` | zh（中文）/ en（英文）|

**方案 B：试试你自己的分级**

比如只想要“JCR Q1 = A，其余 = C”，把 `level` 全改掉就行。

**方案 C：不用它**

删掉 `data/zuel-guide.json`，程序会自动回退到 ablesci 的分区数据：

- 中科院/新锐 1 区 → A
- JCR Q1 → B+
- 2 区 → B
- 其他 → C

### 4. 启动（两种方式）

**方式一：图形界面（推荐）**

```bash
python3 run.py
```

弹出设置窗口：

| 项目 | 说明 |
|---|---|
| 中文关键词 | 最多 5 个，逗号分隔 |
| 英文关键词 | 最多 5 个，逗号分隔（短语空格保留）|
| **输出目录** | PDF 与清单存放位置，可直接编辑或点「浏览…」选择 |
| **年份范围** | 不限 / 最近 3 年 / 5 年 / 10 年 |

点「开始检索」→ 自动跑检索、下载、定级、看板。

**方式二：命令行**

```bash
sh run_all.sh 500 3
```

参数：目标篇数、每词检索页数。


```bash
cd 论文下载流
sh run_all.sh 500 3
```

参数：`目标篇数`、`每词检索页数`。

输出：

```
论文/
├── *.pdf              # 下载的文献（按标题命名）
├── metadata.json      # 全部记录（标题/DOI/期刊/评级/状态）
├── 文献清单.md         # 可读清单
└── 进度看板.html      # 静态看板
```

## 怎么改检索关键词

检索词在两个脚本开头的常量里：

| 脚本 | 常量 | 语言 |
|---|---|---|
| `scripts/batch_collect.py` | `QUERIES` | 英文 |
| `scripts/cnki_search.py` | `QUERIES` | 中文 |

改完直接重跑：

```bash
python3 scripts/batch_collect.py --target 300 --pages 5
```

临时换一批词（不改代码），写个 txt 每行一个词：

```bash
python3 scripts/batch_collect.py --target 300 --queries-file data/queries2.txt
```

## 四个常驻任务

| 任务 | 命令 | 作用 |
|---|---|---|
| 下载守护 | `python3 scripts/watch_downloads.py` | 盯 ~/Downloads，新 PDF 自动入库 |
| 看板服务 | `python3 scripts/board_server.py 8772` | http://127.0.0.1:8772/ 实时进度 |
| 期刊核验 | `python3 scripts/verify_journals.py` | 去 ablesci 查期刊等级 |
| 自动下载 | `python3 scripts/auto_oa_par.py` | 并发版：有 OA 就下，下不了标记手动 |

## 工作流

```
检索（OpenAlex / CNKI）
    ↓
metadata.json（全部候选）
    ↓
定级（指南 + ablesci）
    ↓
┌───────────────┬────────────────────┐
│  auto_oa_par.py │  你点「打开」手动下载  │
│  能下直接入库   │  watch_downloads 接管 │
└───────────────┴────────────────────┘
    ↓
论文/ 目录 + 进度看板
```

## 目录结构

```
论文下载流/
├── scripts/
│   ├── batch_collect.py     # 英文检索 + OA 下载
│   ├── cnki_search.py       # 中文检索（CNKI）
│   ├── verify_journals.py   # ablesci 期刊核验
│   ├── apply_levels.py      # 定级规则
│   ├── auto_oa.py           # 自动下载 OA（串行版）
│   ├── auto_oa_par.py       # 自动下载 OA（并发版，推荐）
│   ├── watch_downloads.py   # 下载守护
│   ├── board.py             # 看板生成
│   ├── board_server.py      # 看板服务
│   ├── stats.py             # 统计汇总
│   ├── board_classify.py    # 分类清单（命中 3/2/1）
│   ├── foundational.py      # 奠基论文采集（引文网络）
│   ├── cleanup.py           # 清理无评级记录
│   └── lib/                 # 公共模块（命名/错误码/JS 表达式）
├── data/
│   ├── zuel-guide.json      # 校定期刊分级（需自行准备）
│   └── journal-verification.json  # ablesci 核验缓存
└── run_all.sh               # 一条命令
```

## 订阅库怎么办

**自动化只能覆盖开放获取（OA）**。Elsevier / Springer / T&F / CNKI 有反爬和登录校验，脚本无法自动通过。

处理方式：

1. `auto_oa_par.py` 把能下的下完；
2. 剩下的标记 `needs_manual`，看板里点「打开」进文章页；
3. 你手动点「PDF下载」；
4. `watch_downloads.py` 自动接管（改名、校验、查重）。

## 数据格式

`metadata.json` 每条记录：

```json
{
  "title": "...",
  "doi": "10.1016/...",
  "venue": "Journal of Financial Markets",
  "year": 2015,
  "issn": "1386-4181",
  "final_level": "A",
  "final_source": "guide",
  "download": "ok",
  "file": "On the determinants of pairs trading profitability.pdf",
  "sha256": "..."
}
```

`download` 状态：`ok` / `not_requested` / `needs_manual` / `dropped` / `fetch_failed:*`。

## 许可

MIT License，见 `LICENSE`。

本工具仅用于学术研究的文献检索与整理。下载的文献内容版权归原作者与出版商所有，使用者应遵守所在机构与出版商的许可协议。