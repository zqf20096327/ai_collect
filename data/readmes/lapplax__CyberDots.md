# CyberDots（原 LingGo Kit · 赛博点阵设计系统 & 灵构 AI 助手套件）

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

> **v2.0.0 品牌与官网**：仓库正式更名为 **CyberDots**（[`lapplax/CyberDots`](https://github.com/lapplax/CyberDots) · [在线文档与交互展厅](https://cyberdots.lapplax.com) · [AI 索引 `llms.txt`](https://cyberdots.lapplax.com/llms.txt)），定位为面向 **Next.js App Router / React** 的**赛博点阵设计系统 + 全栈模块化源码分发套件**。**灵构（LingGo）**保留作为内置 AI Agent 套件专有名称，原有 `src/lib/linggo-*`、`src/components/linggo/`、`src/app/api/linggo/`、`<LingGoDrawer />` 与 `<LingGoMark />` 路径与符号全部原样保持，存量 1.x 宿主无需重写业务接入即可平滑升级。

按 **UI（跨框架视觉令牌 `ui-tokens`、`CyberDotsMark`、`BrandDotLogo`、零依赖点阵图标 `ui-icons`、零依赖点阵图表 `ui-charts`、Mantine 壳层 `ui-base` 与后台控件 `ui-controls`） / Core Runtime（零 UI 运行时内核） / Server（多租户生产服务端骨架） / Addons（11 个按需插件） / Presets（`starter-full` 与 `starter-lite`） / Templates（起步模板）** 模块化组织，由根目录 `registry.json`（共 28 个可分发模块）统一声明依赖与受控边界，通过主 CLI `scripts/cyberdots.mjs`（兼容 1.x 入口 `scripts/linggo.mjs`）或一句话交由 AI Agent 完成安装、同步、差异比对、回流与校验。

> **AI 一句话接入**：`读 https://cyberdots.lapplax.com/llms.txt，为当前项目接入合适的 CyberDots 模块并校验。`

---

## 本地验证与两种使用方式（整套拿来用 / 自由按需选）

使用 Node 22.19 以上版本。在本仓库运行 `node scripts/check-consumer.mjs`，会在临时目录独立安装、编译、构建并以本机模拟模型测试 HTTP 流程，结束后清理。设置 `LINGGO_CHROME` 为 Chrome 可执行文件的绝对路径可附加浏览器打开抽屉检查。`core-starter` 模板为单人内存示例，没有生产鉴权，请只在回环地址试用。

在已准备好依赖和路径别名的空白项目中，推荐使用统一 CLI `scripts/cyberdots.mjs`：

```bash
node scripts/cyberdots.mjs list
node scripts/cyberdots.mjs init --target /path/to/project          # 自动探测目录生成 cyberdots.config.json（兼容 linggo.config.json）

# 整套开箱即用（完整设计系统 + 后台控件 + LingGo AI 助手生产全套）：
node scripts/cyberdots.mjs add starter-full --target /path/to/project
# 轻量设计系统（零 Mantine，仅视觉令牌 + CyberDotsMark + 加载/扫屏动效）：
node scripts/cyberdots.mjs add starter-lite --target /path/to/project
# 纯无头重宿主（只装零 UI 绑定服务端与运行时）：
node scripts/cyberdots.mjs add server --target /path/to/project
# 仅本地开发演示（零鉴权）：
node scripts/cyberdots.mjs add core-starter --target /path/to/project
```

> **快速上手与升级文档**：
> - 开发者接入、选型表与 `U1 / U2 / U3` 扩展槽最小代码模板：见 **[宿主接入与扩展指南](./docs/host-integration-guide.zh.md)**
> - 1.x（LingGo Kit）存量宿主升级 CyberDots 2.0 指南：见 **[v2.0 平滑迁移指南](./docs/migration-to-cyberdots.zh.md)**
> - 在宿主项目里使用 AI 助手协作接入/升级：加载 **[`skills/linggo-host/SKILL.md`](./skills/linggo-host/SKILL.md)**、**[`skills/cyberdots-ui/SKILL.md`](./skills/cyberdots-ui/SKILL.md)** 或连接 **`scripts/cyberdots-mcp.mjs`**

也可继续使用向后兼容入口 `scripts/linggo.mjs`、`scripts/linggo-mcp.mjs` 与 `node scripts/install.mjs /path/to/project`（默认等价于 `add core-starter --no-lock`；`--core-only` 安装核心、抽屉与对应 UI 依赖；`--upgrade-core` 升级受控核心并备份至 `.linggo-backup/`）。目标已存在时默认拒绝覆盖。

---

## 一、三层架构与受控边界（先看懂这一张表）

套件严格采用 **“受控通用层（`managed`） + 宿主自由改造层（`owned`）”** 分离设计。通过 `registry.json` 声明每个模块的落盘路径与归属权：

| 仓库目录 | 定位 | 下游默认落盘目录 | 归属策略 | 升级时行为 |
| :--- | :--- | :--- | :--- | :--- |
| `ui/` | 主题令牌（`--cyberdots-*`）、`CyberDotsMark`（Orbit C-Dot）、点阵按钮/箭头、全屏扫光唯一源 `DotWipeOverlay`（含 `LingGoDotWipeOverlay` 桥接）、后台控件 `ui-controls` | `src/app/tokens.css`、`src/app/globals-custom.css`、`src/components/admin/*`、`src/components/common/*`、`src/components/linggo/LingGoDotWipeOverlay.tsx`、`src/controls/*` | **`managed`** | SHA-256 护栏同步；本地改动默认拦停（`--force` 先备份再覆盖） |
| `src/lib/linggo-core/` | 灵构纯 Agent 运行时内核（`core-runtime`：流式增量、图片 LRU、$O(N)$ 裁剪、计费，零 UI 依赖） | `src/lib/linggo-core/` | **`managed`** | 整目录备份后重建（保留同目录其他受控项） |
| `src/lib/linggo-server/` | 灵构多租户生产服务端骨架（`server`：鉴权/租户隔离、抢占幂等、`use()` 中间件与 `guards` 原语，零 UI 依赖） | `src/lib/linggo-server/` | **`managed`** | 按清单受控同步；可独立于前端 UI 局部升级 |
| `src/components/linggo/` | 灵构 AI 助手抽屉（`LingGoDrawer`、`LingGoMark`、确认卡片、设置弹窗、动态骨架屏） | `src/components/linggo/` | **`managed`** | 整目录备份后重建（与 `dot-wipe` 共存不冲突） |
| `addons/` & `src/lib/linggo-server/addons/` | 11 个独立可选插件（9 个前端/工具包 + `addon-tool-loopback` / `addon-pi-runner`） | `src/lib/linggo-adapter/addons/*`、`src/lib/linggo-server/addons/*`、`src/lib/linggo-i18n/*`、`tools/linggo-addons/*` | **`managed`**（`doc-parser/route.ts` 覆写为 `owned`） | 按需单独安装与升级，互不冲突 |
| `templates/` | 宿主接入起步模板（`core-starter` / `production-starter`、`LingGoMount`、`RouteDotWipe`、`prisma`） | `src/lib/linggo-adapter/`、`src/app/api/linggo/`、`prisma/` 等 | **`owned`** | 拷入后归宿主自由改造，`sync` 永远跳过不覆盖 |

> **核心铁律**：永远不要把业务工具、数据库查询或权限校验写进 `src/lib/linggo-core/`、`src/lib/linggo-server/`、`src/components/linggo/` 或 `ui/`。所有业务代码都放在 `src/lib/linggo-adapter/`、`src/app/api/linggo/` 或你项目自己的业务目录里，并通过 `U1/U2/U3` 扩展槽接入，这样后续执行 `cyberdots.mjs sync` 升级时不会与业务冲突。

### 架构总览与核心请求流

![CyberDots v2.0 模块化架构总览](./docs/assets/cyberdots-v2-architecture.svg)

![CyberDots v2.0 文件落盘目录树与受控边界](./docs/assets/cyberdots-v2-file-tree.svg)

![LingGo Agent 核心请求流时序与安全护栏](./docs/assets/cyberdots-v2-request-flow.svg)

**三种宿主装配路线与三条请求防线**：
- **装配路线**：`starter-full`（全栈开箱：UI + Mantine 控件 + LingGo 抽屉与服务端）、`starter-lite`（零 Mantine 轻量设计系统：`ui-tokens` + `CyberDotsMark` + `DotWipe`，兼容 shadcn/Tailwind）、`server`（纯无头重宿主：只拉服务端与运行时，UI/路由全归宿主）。
- **`POST /chat` 并发与幂等防线**：先鉴权并透传 `U1 <TExtras>`，通过 `activeRunId` 原子锁保证同会话仅 1 个活跃 run、`clientRequestId` 幂等复用，写工具经 `U2 use()` 审计后执行。
- **`GET /stream?afterSeq=N` 零查库重连**：内存 Ring Buffer 命中活跃 run 且校验 `ownerSub / scopeId` 通过后，走 **0-SQL 快路径**增量回放 `seq > afterSeq` 的预编码帧并无缝续传。
- **`POST /confirm` 预抢占防锁死**：`use(middleware)` 先于 `claimPendingAction()` 执行；业务风控或归档锁拦截时卡片保持 `pending` 不锁死，`activeBizOpKey` 防止并发重复执行，完成后可选挂载 `U3 addon-tool-loopback` 写回会话。

---

## 二、套件目录结构

```text
./
├── registry.json                    # 统一分发清单（28 个 Item、starter-full / starter-lite 预设、ui-icons、ui-charts、拓扑依赖、managed/owned 边界）
├── package.deps.json                # 核心必填与可选依赖版本参考清单（cyberdots@2.1.1）
├── ui/                              # 【UI 层】视觉底座、点阵动效、零依赖图标/图表与通用后台表单控件（全仓唯一源）
│   ├── styles/                      # tokens.css、mantine-overrides.css 与兼容入口 globals-custom.css
│   ├── components/                  # CyberDotsMark / AdminThemeProvider / AdminThemeToggle / AdminDotArrowIcon / AdminDotButton / BrandDotLogo
│   ├── effects/                     # DotMatrixLoading / DotWipeOverlay（dot-wipe 主源）与 LingGoDotWipeOverlay（薄兼容桥接）
│   ├── icons/                       # 零依赖点阵图标套件（ui-icons：28 枚 24×24 点阵 SVG 图标 + CyberDotsIcon）
│   ├── charts/                      # 零依赖点阵图表套件（ui-charts：CyberDotsBarChart / HorizontalBarChart / StackedBarChart / WaveStage / ChartCard）
│   ├── controls/                    # 6 个通用后台表单控件（ui-controls）
│   └── assets/                      # logo-mark.png / brand-dot-logo.svg（中性示例点阵资产）
├── src/                             # 【LingGo Agent Core & Server 层】零业务耦合内核、多租户服务端与可选抽屉 UI
│   ├── lib/linggo-core/             # core-runtime：纯运行时、增量流、图片 LRU 与上下文裁剪
│   ├── lib/linggo-server/           # server：鉴权、抢占幂等、use() 中间件、guards 与 addons/
│   └── components/linggo/           # core 专属抽屉、LingGoMark、确认卡片、设置弹窗、动态骨架屏
├── addons/                          # 【Addons 层】9 个前端/工具与 QA 插件（另含 2 个服务端插件，共 11 个，详见 addons/README.md）
│   ├── image-tools/                 # 看图元数据 + 像素/百分比裁图（image_inspect / image_crop）
│   ├── vision-locate/               # 1px 级子图模板匹配定位（image_match_slices）
│   ├── vision-diff/                 # 两张图像素级对比与差异图生成（image_pixel_diff）
│   ├── doc-parser/                  # 多格式文档解析器（parser.ts 受控，route.ts 归宿主 owned）
│   ├── live-viewport/               # 16:9 实时直播视口 + 按需 MJPEG 推流
│   ├── i18n/                        # 可插拔 5 语种国际化插件（zh_CN/zh_HK/en_US/ja_JP/ko_KR、零 UI 切换器与词典桥接）
│   ├── vision-hybrid/               # macOS Apple Vision 本地 OCR + Pillow 混合定位
│   ├── net-observer/                # 只读被动 TCP 抓包与点击回包校验
│   ├── game-qa-kit/                 # 手游测试标准化状态机与用例契约
│   └── README.md
├── templates/                       # 【Templates 层】拷走后归宿主自由改动的起步模板
│   ├── adapter/                     # store.ts / config.ts / tools.ts
│   ├── api/linggo/                  # 9 个 Next.js App Router 路由
│   ├── app/LingGoMount.tsx          # 全局挂载组件示例
│   ├── route-dot-wipe/              # Next.js / React Router 路由扫光封装模板（DotWipeOverlay）
│   └── prisma/linggo.prisma         # 生产持久化 Prisma 表结构片段
├── scripts/
│   ├── cyberdots.mjs                # 2.0 主 CLI（list / init / add / sync / diff / push-back / verify / migrate-v2 / build-registry）
│   ├── cyberdots-mcp.mjs            # 2.0 stdio MCP 服务，共 6 个工具（支持本地源码与 --registry 远程源）
│   ├── linggo.mjs / linggo-mcp.mjs  # 1.x 薄兼容桥接入口
│   ├── build-registry-dist.mjs      # 生成静态可托管 Registry 产物（index.json / items/*.json / llms.txt + SHA-256）
│   ├── lib/remote-registry.mjs      # 远程静态 Registry 拉取与 SHA-256 完整性校验
│   ├── dot-logo-tool.py             # 点阵 Logo 制作 CLI（sample / eval / emit，对齐 CyberDotsMark / LingGoMark 语言）
│   ├── lib/registry-engine.mjs      # 统一分发引擎（双轨配置/锁兼容、migrate-v2、依赖展开、整目录备份回退）
│   ├── install.mjs                  # 旧版核心安装/升级入口（薄封装，100% 向后兼容）
│   ├── sync-ui.mjs                  # 旧版 UI 同步/校验入口（薄封装，兼容 linggo-ui.lock.json）
│   ├── sync-from-host.mjs           # 旧版组件回流入口（自动排除 dot-wipe 防重复文件复活）
│   ├── check-consumer.mjs           # 独立消费者与插件类型检查
│   └── check-upgrade.mjs            # 老项目升级与备份回退演练
├── skills/
│   ├── cyberdots-ui/SKILL.md        # CyberDots UI 起盘与多项目安全同步规范
│   ├── linggo-host/SKILL.md         # 宿主项目接入 LingGo Agent 套件、扩展槽集成与生产校验 AI 规范
│   └── dot-matrix-logo/SKILL.md     # 品牌图标高保真点阵化与导出规范
├── deploy/
│   └── cf-site/                     # Cloudflare Workers 官方展厅 + 公开静态 Registry（cyberdots.lapplax.com / llms.txt）
└── demo/                            # CyberDots 2.0 交互式全能力展厅（文档导航 + 交互画廊 + 点阵 Logo 取色工作台）
```

---

## 三、5 分钟快速上手（统一 CLI，零数据库跑通）

### 前置要求
- Next.js `>= 15`（App Router）、React `>= 19`、Tailwind CSS `>= 4`
- 目标项目已配置 `tsconfig.json` 路径别名 `@/*` 指向 `src/*`
- 仅使用 `ui-base`、`ui-mantine`、`ui-controls` 或 `starter-full` 时，安装对应的 Mantine 依赖，在根布局包裹 `<MantineProvider>`（或接入 `ui-base` 中的 `<AdminThemeProvider>`）并引入 `@mantine/core/styles.css`

### 第 1 步：使用统一 CLI 安装模块

在 CyberDots 仓库根目录下执行（把 `<目标项目>` 换成你的实际路径）：

```bash
# 查看全部 26 个可分发模块（含 starter-full 与 starter-lite 预设）
node scripts/cyberdots.mjs list

# 方式一：整套安装（Mantine 壳层 + 后台控件 + LingGo AI 助手生产全套）
node scripts/cyberdots.mjs add starter-full --target <目标项目>

# 方式二：轻量设计系统（零 Mantine，仅视觉令牌 + CyberDotsMark + 扫屏动效）
node scripts/cyberdots.mjs add starter-lite --target <目标项目>

# 方式三：本地开发演示（一键展开 dot-wipe -> ui-tokens -> core -> core-starter）
node scripts/cyberdots.mjs add core-starter --target <目标项目>

# 按需自由叠加可选插件
node scripts/cyberdots.mjs add addon-doc-parser addon-image-tools --target <目标项目>
```

CLI 会在安装结束后自动检查目标项目 `package.json`，并打印缺失的 `npm install ...` 安装命令（不会静默修改目标 `package.json`）。核心必填依赖如下（对应 `package.deps.json`）：

```bash
npm install @earendil-works/pi-agent-core @earendil-works/pi-ai lucide-react sharp zod
```

> 说明：`sharp` 用于视觉看图与大图自动压缩，因 `pi-runtime.ts` 顶层直接引用，属于必填依赖。

### 第 2 步：在布局中挂载 `<LingGoMount />`

打开目标项目的 `src/app/layout.tsx`（或后台专属 `layout.tsx`），在布局中挂载组件：

```tsx
import './globals.css';
import LingGoMount from '@/components/LingGoMount';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="zh-CN">
      <body>
        {children}
        <LingGoMount />
      </body>
    </html>
  );
}
```

> 单独安装核心时，在全局 CSS 中加入 `@import "./tokens.css";`。使用 `ui-base` 时由 `globals-custom.css` 引入。`LingGoMount.tsx` 内部已经自动 `import '@/components/linggo/linggo.css'`，不需要重复在全局 CSS 中引入。若接入了 `ui-controls`，记得在 `globals.css` 中 `@import "../controls/controls.css";`。

### 第 3 步：配置模型并验证跑通

启动目标项目（`npm run dev`），有两种方式配置模型（任选其一，弹窗配置优先级高于环境变量）：

- **方式 A（推荐，界面配置）**：点击页面上的「灵构」悬浮按钮 → 打开右上角齿轮「设置」→ 填入支持 `/v1/responses` 的 **API Base URL**（如 `https://your-gateway.com/v1`）、**API Key** 和 **默认模型名** → 点击「测试连通性」通过后点「保存并生效」。
- **方式 B（环境变量兜底）**：在目标项目 `.env.local` 中写入：
  ```env
  AI_API_BASE_URL=https://your-gateway.com/v1
  AI_API_KEY=sk-xxxx
  AI_MODEL=gpt-5
  ```

**验证清单**：
1. 点击欢迎卡片上的快捷提示「查看当前工作区概览」→ 应看到调用 `workspace_get_summary` 工具并返回当前时间。
2. 发送「帮我删除 ID 为 demo-001 的记录」→ 应触发 `workspace_delete_record` 并弹出**高危操作待确认卡片**，点击「确认执行」后完成执行。

---

## 四、如何编写与组织你的业务工具

### 1. 工具应该放在哪里？

入口文件固定为 **`src/lib/linggo-adapter/tools.ts`**。建议按项目体量分两种方式组织：

- **小型项目 / 起步阶段（10 个工具以内）**
  直接全写在 `src/lib/linggo-adapter/tools.ts` 的 `LINGGO_TOOLS` 数组里，工具定义、执行函数和同文件的 `buildSystemPrompt` 放在一起，改一个文件即可生效。
- **中大型项目（超过 10 个工具，或涉及复杂业务逻辑）**
  把 `tools.ts` 保持为轻量的**“总注册表/接线板”**，把真正干活的业务代码拆分到你自己的目录中：
  ```text
  src/lib/linggo-adapter/
  ├── config.ts          # 模型与计费配置
  ├── store.ts           # 存储层（内存或 Prisma）
  ├── prompt.ts          # 复杂系统提示词（工具多了可从 tools.ts 拆出）
  ├── tools.ts           # 工具总注册表（只做声明、风险分级和调用转发）
  └── handlers/          # 按业务域拆分的工具实现（也可直接复用 src/lib/services/*）
      ├── orders.ts
      └── users.ts
  ```

### 2. 三级风险机制（`risk` 字段）

每个注册工具都必须声明 `risk`，运行时会自动按风险级别处理：

| 风险级别 | 执行方式 | 适用场景 |
| :--- | :--- | :--- |
| `read` | 自动**并行**执行，不打断用户 | 查询列表、读取详情、状态诊断、搜索 |
| `write` | 自动**顺序**执行，防止并发写冲突 | 新增/修改记录、保存草稿、更新配置 |
| `destructive` | **自动挂起并弹出前端人工确认卡片**，用户点「确认执行」后由 `/api/linggo/confirm` 真正触发 | 删除数据、批量覆盖、回滚、发版、扣款等不可逆操作 |

### 3. 新增一个业务工具的完整示例

打开 `src/lib/linggo-adapter/tools.ts`，往 `LINGGO_TOOLS` 数组追加一项：

```ts
{
  name: 'order_get_detail',
  title: '查询订单详情',
  description: '根据订单号查询订单状态、金额与物流进度（只读）',
  risk: 'read',
  schema: {
    type: 'function',
    name: 'order_get_detail',
    description: '根据订单号查询订单详情',
    parameters: {
      type: 'object',
      properties: {
        orderNo: { type: 'string', description: '订单号，例如 ORD-20260001' },
      },
      required: ['orderNo'],
    },
  },
  execute: async (args) => {
    const orderNo = String(args.orderNo || '').trim();
    if (!orderNo) {
      return {
        ok: false,
        summary: '缺少订单号',
        outputText: JSON.stringify({ ok: false, error: 'orderNo 不能为空' }),
      };
    }

    // 调用你项目自己的数据库或服务层
    const order = await findOrderByNo(orderNo);
    return {
      ok: true,
      summary: `已查询订单 ${orderNo}`,
      outputText: JSON.stringify({ ok: true, order }, null, 2),
      // 如果是写工具并希望通知前端刷新页面数据，可返回：
      // writtenToDraft: true,
    };
  },
}
```

**写好工具的 3 条经验**：
1. `summary` 给用户看（显示在工具执行时间线里），尽量简短明确；`outputText` 给模型看，建议返回结构化 JSON 字符串。
2. 涉及精确计算、坐标/金额换算、状态汇总时，务必在工具代码里算好再返回，不要让大模型心算。
3. 同步在同文件的 `buildSystemPrompt()` 里补充 1~2 句业务规则（比如“查询订单前先确认订单号，删除操作必须说明影响范围”）。

---

## 五、生产环境上线改造清单

默认模板为了让你 1 分钟跑通，使用的是**纯内存存储 + 无鉴权**。上线前按顺序完成下面 4 项即可：

### 1. 接入权限校验与多用户/多租户隔离
打开 `src/app/api/linggo/**/route.ts` 的 9 个路由文件，在每个 `GET` / `POST` / `PUT` / `DELETE` 顶部加上你项目的鉴权函数：

```ts
const session = await requireAuth(req);
if (!session) {
  return NextResponse.json({ ok: false, message: '未登录' }, { status: 401 });
}
```

如果系统有多个工作区、站点或用户隔离，把 `session.userId` 或 `session.workspaceId` 作为 `scopeId` 传给 `linggoStore`（并在 `GET/DELETE /conversations/[id]`、`rewind`、`confirm` 中校验归属权）。

### 2. 切换为 Prisma 数据库持久化
内存版 `store.ts` 在服务重启或 Serverless 冷启动时会清空历史会话。上线持久化只需两步：
1. 把 `./templates/prisma/linggo.prisma`（或通过 `node scripts/cyberdots.mjs add prisma-schema --target <目标项目>` 安装）中的表结构合并进你的 `prisma/schema.prisma`（SQLite 去掉 `@db.Text`），执行 `npx prisma migrate dev`。
2. 保持 `src/lib/linggo-adapter/store.ts` 的对外方法名不变，将内部 `Map` / 数组读写替换为 `prisma.lingGo*` 查询（并将方法改为 `async`，同步在 API 路由调用处加上 `await`）。

### 3. 定制悬浮抽屉外观与上下文
编辑 `src/components/LingGoMount.tsx`，通过 `<LingGoDrawer />` 的 props 定制你的品牌与业务上下文：
- `apiBasePath`：API 路由前缀，默认 `"/api/linggo"`。
- `brandTitle` / `wakeLabel` / `headerSubtitle`：品牌名、悬浮唤醒按钮文案与副标题。
- `welcomeCard`：空对话状态下的欢迎卡片标题、能力清单和快捷提问按钮。
- `showScopeFilter`：是否显示“按站点/工作区筛选”，单租户项目设为 `false`。
- `uploadUrl`：如果你希望支持对话上传图片/附件，指向你自己的上传接口（需返回 `{ ok: true, url, filename, contentType, size }`）；不需要上传功能时可不传。
- `pageContext`：把当前页面路由、选中记录 ID 等实时状态传进去，模型就能自动感知“用户正在看哪一页”。

### 4. 可选附带工具包（Add-ons）
套件的 `addons/` 目录额外附带了 **9 套完全可选**的前端/通用工具与 QA 插件（`image-tools`、`vision-locate`、`vision-diff`、`doc-parser`、`live-viewport`、`i18n`、`vision-hybrid`、`net-observer`、`game-qa-kit`），另含 2 个服务端插件（`addon-tool-loopback`、`addon-pi-runner`），共 11 个。不需要时可以完全忽略；需要哪一套就用 `node scripts/cyberdots.mjs add addon-<名称> --target <目标项目>` 单独接入。通用后台表单控件已归入 UI 层的 `ui/controls/`（Item ID：`ui-controls`）。完整安装命令、代码示例与自定义存储回调见 **[`addons/README.md`](./addons/README.md)**。

---

## 六、同步、回流、校验与 1.x 向后兼容

使用统一 CLI 管理已接入项目的日常生命周期：

```bash
# 只读对比宿主与上游差异（自动跳过 owned 文件）
node scripts/cyberdots.mjs diff --target <目标项目>

# 安全升级受控文件（遇到本地改动默认退出码 2 拦停；--force 先整目录备份再升级）
node scripts/cyberdots.mjs sync --target <目标项目>
node scripts/cyberdots.mjs sync --target <目标项目> --force

# 1.x 存量宿主迁移旧前缀、旧事件名或配置/锁文件至 2.0（默认仅预演，加 --apply 写入）
node scripts/cyberdots.mjs migrate-v2 --target <目标项目> [--legacy-prefix <prefix>] --apply

# 若宿主改了通用 UI/核心并希望回流至本仓库（默认预览，加 --apply 写入唯一源）
node scripts/cyberdots.mjs push-back --target <目标项目>
node scripts/cyberdots.mjs push-back --target <目标项目> --apply

# 确定性校验（锁文件哈希、CSS 引入、AdminThemeProvider、原版 LingGoDrawer、持久化规范）
node scripts/cyberdots.mjs verify --target <目标项目>

# 构建静态远程 Registry（供无本地 clone 宿主通过 --registry <url> 或 CYBERDOTS_REGISTRY 拉取）
node scripts/cyberdots.mjs build-registry --out dist/registry
```

> 若宿主机器未克隆本仓库，可先执行 `node scripts/cyberdots.mjs init --target <目标项目> --registry <静态源URL>`，之后 `add` / `sync` / `diff` / `verify` 会自动读取 `cyberdots.config.json`（兼容 `linggo.config.json`）中的远程地址（私有源配合 `CYBERDOTS_REGISTRY_TOKEN` / `LINGGO_REGISTRY_TOKEN`）并逐文件校验 SHA-256；详见 [宿主接入与扩展指南](docs/host-integration-guide.zh.md#五无本地-clone静态托管与---registry-远程拉取)。

### 局部同步与历史项目回退

追加安装和局部同步只刷新本次检查过的受控文件及其依赖的哈希。其他模块的本地修改仍会在下次同步时触发拦截。旧版本已经错误记录的本地修改无法自动识别，升级前请先检查 `git diff` 和 `cyberdots.mjs diff`，保存需要保留的改动。

对旧项目执行 `install.mjs <项目> --upgrade-core` 或 `cyberdots.mjs sync --items core --force --no-lock --target <项目>` 时，有变更才生成 `.linggo-backup/<时间戳>/core-upgrade.json`。使用同一版套件，传入输出中的备份目录名即可回退。

```bash
node scripts/install.mjs /path/to/project --rollback-core <备份时间戳>
```

回退前会校验全部待恢复的文件与备份。它会恢复被覆盖、被清理的文件，移除本次新增且未修改的文件，跳过已还原文件。发现升级后的新修改时以退出码 2 停止，先保存或合并修改再重试。旧格式备份和普通有锁同步不适用这条命令。

### 通过 MCP 接入

在客户端配置 stdio 服务，命令为 `node`，参数为本机 `scripts/cyberdots-mcp.mjs`（1.x 兼容 `scripts/linggo-mcp.mjs`）的绝对路径（无本地仓库的宿主可加传 `"--registry", "https://cyberdots.lapplax.com"` 或设置环境变量 `CYBERDOTS_REGISTRY` / `CYBERDOTS_REGISTRY_TOKEN`，兼容 `LINGGO_REGISTRY*`）。`cyberdots-mcp.mjs` 暴露 `cyberdots_*` 工具（旧入口 `linggo-mcp.mjs` 对应 `linggo_*`，语义完全一致）：先用 `cyberdots_list_items` 选模块，再用 `cyberdots_get_item` 查看依赖、文件映射和源码（含 `docs` 接入提示）。需要目标项目的工具请传 `targetDir` 绝对目录，`force` 等开关使用布尔值。

- `cyberdots_plan_install` 只读预演。`files` 对应安装时的 `plannedWrites`，已安装且未变的传递依赖会跳过。若存在文件冲突，工具返回 `isError`。`depCheck` 分别列出缺少的必填依赖、可选依赖和系统要求。`hasPackageJson` 为 `false` 时未检查 npm 依赖。
- `cyberdots_add_items` 的 `written` 列出实际写入的相对路径，预演时为空。`cyberdots_sync` 升级已安装模块。两个工具都支持 `dryRun`。`cyberdots_verify_and_diff` 返回校验结果与差异列表，检查本地改动时请同时查看 `diff.dirty`。

### 配套点阵 Logo 制作工具（`scripts/dot-logo-tool.py` + `skills/dot-matrix-logo`）

需要将新品牌图标还原为对齐 `CyberDotsMark` / `LingGoMark`（`#141413` 深炭底、`#f5f5f3` 亮白点、`#30302d` 底纹点、零 Mantine 依赖）的 N×N 点阵 SVG 与 React 组件时，配合 `skills/dot-matrix-logo/SKILL.md` 执行以下 3 条命令（依赖本机 Python 3 + `Pillow` + `numpy`）：

```bash
# 1. 多阶 7×7 面积采样 + 窄缝侦测 + 多尺寸双底预览图
python3 scripts/dot-logo-tool.py sample ui/assets/logo-mark.png --grids 15,19,21,23 --out-dir /tmp/dot-work

# 2. 手修 ASCII 矩阵后复评宽高比与保比例 IoU/Dice（支持直接传入 .tsx）
python3 scripts/dot-logo-tool.py eval ui/assets/logo-mark.png /tmp/dot-work/grid_23.txt --out /tmp/dot-work/eval.png

# 3. 确定性导出独立 SVG 与零 Mantine 依赖 React TSX 组件
python3 scripts/dot-logo-tool.py emit /tmp/dot-work/grid_23.txt --svg ui/assets/brand-dot-logo.svg --tsx ui/components/BrandDotLogo.tsx --name BrandDotLogo --label "CyberDots Logo"
```

### 兼容与验证

- `scripts/cyberdots.mjs` / `scripts/cyberdots-mcp.mjs` 与 1.x `scripts/linggo.mjs`、`scripts/linggo-mcp.mjs`、`scripts/install.mjs`、`scripts/sync-ui.mjs`、`scripts/sync-from-host.mjs` 共用同一引擎，100% 保留原有参数、退出码与 `linggo.lock.json` / `linggo-ui.lock.json` 格式。
- `cyberdots.lock.json` 与 `linggo.lock.json` / `linggo-ui.lock.json` 采用双轨优先级解析并在原有锁文件上原位更新，不制造重复锁冲突；无锁老项目可通过 `cyberdots.mjs sync --target <项目> --items core --force --no-lock`（或 `install.mjs <项目> --upgrade-core`）无痛接管升级。
- 维护者在发版前运行 `make test`、`make check` 与 `node scripts/check-upgrade.mjs`。大/次版本发版（如 `1.8 → 2.0`）须同步更新 `demo/src/lib/landing-copy.ts` 首页文案与 `reviewedForMinor`（`make test` 自动校验）。版本历史见 [CHANGELOG](CHANGELOG.md)。

---

## 七、常见问题排查（FAQ）

- **构建报 `Cannot find module 'sharp'`**
  `pi-runtime.ts` 顶层静态引入了 `sharp`，请确认已执行 `npm install sharp`。
- **打开抽屉报错或样式错乱**
  先检查全局 CSS 是否引入 `tokens.css` 或 `globals-custom.css`，以及挂载组件是否引入 `linggo.css`。使用 Mantine 适配层时，再检查 `<MantineProvider>` 和 `@mantine/core/styles.css`。
- **配置测试连通性失败**
  检查网关是否支持 OpenAI **`/v1/responses`** 协议（非旧版 `/v1/chat/completions`），以及 Base URL 结尾是否填写正确（如 `https://xxx/v1`，无需手动拼接 `/responses`）。
- **刷新或重启服务后历史对话消失**
  默认模板使用内存版 `store.ts`（存储在 `globalThis.__linggoKitStore`），服务进程重启会清空。请按「第五章第 2 节」切换为 Prisma 持久化。
- **高危工具没有弹出确认卡片**
  检查 `src/lib/linggo-adapter/tools.ts` 中该工具的 `risk` 是否明确设置为 `'destructive'`。

---

## 开源协议（License）

本仓库采用 [MIT License](./LICENSE)，允许自由使用、复制、修改、合并、发布、分发与商业集成。

---

## Agnir Project Instructions

Agnir 连续性激活与操作规范入口见根目录 [`AGNIR.md`](AGNIR.md)（本节仅作向后兼容定位，请从项目根 `AGENTS.md` → `AGNIR.md` → `AGNIR.yaml` 进入）。
