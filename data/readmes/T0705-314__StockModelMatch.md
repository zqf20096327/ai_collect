# 新能源股票买入信号预测与模型推荐

**能否根据一只股票的量价特征，提前为它选出更合适的分类模型？** StockModelMatch 以中证新能源指数和 55 只股票为样本，比较随机森林、XGBoost 和正则化逻辑回归，再用马氏距离与 K 近邻方法做模型选择。

[下载交互报告](https://github.com/T0705-314/StockModelMatch/raw/refs/heads/main/docs/report.html)（保存后用浏览器打开）　[研究方法与结果核对](docs/methods.md)　[逐股验证表](reference/validation.csv)

![40 只股票的模型比较与 15 只验证股的选模结果](docs/overview.svg)

## 三个发现

- **指数分类。** 从 51 个技术指标中筛选出 41 个用于随机森林。论文表 5 记录的测试准确率从 61.82% 上升到 70.00%，提高 8.18 个百分点。测试集为 110 个交易日。
- **单只股票和整体平均的结论不同。** 按论文表 8 的最佳标签，随机森林在 40 只股票中占 23 只，逻辑回归占 14 只，XGBoost 占 3 只。按股票等权平均，逻辑回归以 63.96% 排名第一。
- **推荐表现受基准影响。** 按表 11 复算，15 只新股票中有 9 只选中最优模型，含 1 只并列。推荐方案平均准确率为 66.00%，高于固定使用随机森林或 XGBoost，略低于固定使用逻辑回归的 66.242%。这组数据不足以说明逐股选模普遍占优。

> **结果口径**　论文表 12 原载推荐方案 66.85%、基准 65.21%，与表 11 逐股计算不一致。两个表均保留在 [reference](reference) 中。上图使用可逐行核对的表 11。选模命中率、分类准确率是不同指标，项目没有测算实盘收益。

## 从行情到推荐

| 阶段 | 输入与操作 | 输出 |
|---|---|---|
| 整理行情 | Tushare 日线，检查证券代码、日期、重复记录和价格范围 | 1 个指数、40 只开发股和另外 15 只验证股 |
| 构建特征 | 用 R、TTR 和 zoo 计算均线、动量、波动率、量价相关性等 | [51 项指标和三套特征子集](config/features.csv) |
| 比较模型 | 以指数为起点，分别评估 3 个模型，在开发股上计算第一名和第二名的准确率差值 | 每类模型取 3 只代表股 |
| 选择模型 | 将每只股票表示为 10 个统计量，计算其与代表股的马氏距离 | 逐股推荐、近邻明细与固定模型对照 |

## 本地运行

在项目根目录执行。复核论文只需 R，无需账号或原始行情。也可以直接打开 [交互报告](docs/report.html)，切换固定模型、筛选命中状态并按差值排序。

```sh
Rscript --vanilla run.R audit
```

运行行情实验需要 R 环境和 Python 3.10 以上版本。下载器只使用 Python 标准库。按需安装 R 包后，在终端中通过环境变量 `TUSHARE_TOKEN` 提供个人凭据，或使用下方的隐藏输入方式。不要将密钥写进代码、命令历史或 Git。

```sh
Rscript --vanilla scripts/install.R
python scripts/download.py --prompt
Rscript --vanilla run.R all
```

若 Tushare 指数额度不足，可执行 `python scripts/download.py --index-source csi --prompt`。该选项仅对指数使用[中证指数官网](https://www.csindex.com.cn/zh-CN/indices/index-detail/399808)的公开日线，个股仍用 Tushare。两种指数来源分开缓存，源站保留精度不同，`data/manifest.csv` 和导出行情标记了实际来源。只有 Tushare 的请求会用到个人密钥。

如果只需要个股，可以执行 `python scripts/download.py --stocks-only --prompt` 和 `Rscript --vanilla run.R all --stocks-only`，只跑 55 只股票。重新执行下载命令时校验并复用已有文件，显式指定 `--refresh` 才重新请求已有标的。

| 命令 | 用途 | 输出 |
|---|---|---|
| `Rscript --vanilla run.R audit` | 离线核对原表与口径 | `results/reference/` |
| `Rscript --vanilla run.R export` | 合并行情、特征、标签、样本划分和画像 | `data/export/` |
| `Rscript --vanilla run.R legacy` | 保留原代码标签、个股随机划分和近邻决策 | `results/legacy/` |
| `Rscript --vanilla run.R temporal` | 按时间分隔特征、训练标签和评估期 | `results/temporal/` |
| `Rscript --vanilla run.R tune` | 可选的指数扩展窗口调参，独立于前三项 | `results/tuning/` |
| `python scripts/report.py` | 以论文原表重新生成 HTML 和 SVG | `docs/` |

`all` 顺序执行前三项。仅个股模式的重跑目录加 `_stocks` 后缀。原始行情和运行输出只保存在本机。

## 导出数据与离线复跑

```sh
Rscript --vanilla run.R export
Rscript --vanilla run.R all --from-export
```

第一条命令将下载的行情合并为四份带 UTF-8 签名的 CSV，可用 Excel 直接打开。换设备后，将 `quotes.csv` 放在项目的 `data/export/` 下，安装 R 依赖，再执行第二条命令。无需 Python、网络或密钥。默认运行使用 `data/raw/` 的分证券行情，`--from-export` 显式改用合并文件重新计算所有特征。

| 导出文件 | 字段用途 |
|---|---|
| `quotes.csv` | 日行情及 `in_study` 区间标记。指数额外返回日期也会保留 |
| `inventory.csv` | 标的起止日期、原始行数、有效行数和各实验划分 |
| `features.csv` | 51 列技术指标、两个版本的标签及样本用途。仅 `MACD_diff` 在旧版有单独替代列 `MACD_diff_legacy` |
| `profiles.csv` | 55 只股票在时间验证的外层测试开始前的 10 项量价统计量 |

`y_temporal` 和 `y_legacy` 是分类标签。模型输入列由 `config/features.csv` 明确指定，不含标签、未来日期和切分标记。`excluded` 表示因时间边界或评估区间而排除。两条命令均可加 `--stocks-only`，改用 `data/export_stocks/`。这些本地文件不进入版本库。

## 验证

```sh
Rscript --vanilla run.R test
python -m unittest discover -s tests
```

R 测试先核对原表、投票、AUC 与代码关联。安装依赖后还会用合成行情检查特征数量、未来数据隔离、三种模型及时间窗口调参。Python 测试检查行情校验、缓存和重定向处理。

- 数据说明见 Tushare 官方文档的 [A 股日线](https://tushare.pro/document/2?doc_id=27) 和 [指数日线](https://tushare.pro/document/2?doc_id=95)。数据可用范围和调用频次取决于账号。仓库不分发原始行情。
- [方法说明](docs/methods.md) 记录原稿、原代码与新增时间验证的差异，以及研究限制和复核示例。
