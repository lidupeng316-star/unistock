# UniStock

多市场股票低估值筛选与行情工具。核心思路：**一只股票的 PE、PB、
PS 与价格同时处于各自近 5 年历史分布的低分位、且自由现金流
为正时，它相对自身历史是便宜的；而便宜股票扎堆出现的日子，
往往是市场底部**。UniStock 把这套口径算出来、筛出来、画出来，
其余功能都围绕这件事展开。

> 本项目仅做数据筛选与展示，不构成投资建议。分位低只说明相对
> 自身历史便宜，不代表未来收益；便宜也可能有便宜的理由（基本面
> 恶化、行业衰退等），请自行做基本面核查。

## 策略（v2.0.0 公开版口径）

低估值 + 拥挤日择时。核心思路：**便宜股票扎堆出现的日子，
往往是市场底部**。平时一只都不买；当某天全市场同时满足
「足够便宜」的股票达到 20 只以上（拥挤日），才出手分批买入。

### 入选条件（默认参数，设置面板可调）

| 条件 | 默认值 | 说明 |
| --- | --- | --- |
| PE 分位 | ≤ 6% | 当前 PE(TTM) 在近 5 年 PE 序列中的百分位 |
| PB 分位 | ≤ 22% | 当前 PB 在近 5 年 PB 序列中的百分位 |
| PS 分位 | ≤ 2% | 当前 PS(TTM) 在近 5 年 PS 序列中的百分位；PS = 总市值 / 营收 TTM |
| 价格分位 | ≤ 25% | 当前收盘价在近 5 年前复权收盘价中的百分位 |
| 总市值 | ≤ 100 亿元 | 偏中小盘 |
| PE(TTM) | 3 – 30 | 剔除极端低 PE 的数据异常与高估值 |
| 自由现金流 | > 0 且 FCF 收益率 ≥ 3% | FCF = 最新年报经营活动现金流净额 − 购建长期资产支付的现金；FCF 收益率 = FCF / 总市值 |
| 板块 | 剔除科创板（688/689） | 保留创业板 |

历史不足约 4.5 年的股票不进入截面。分位均为当日口径
（只用信号日之前的数据计算，不使用未来信息）。

### 拥挤日与仓位

- **拥挤日门**：当日入选股票 ≥ 20 只才算出信号；不足 20 只
  视为没有信号，不买入。便宜货扎堆是底部特征，零星几只
  便宜往往只是个股自身问题。
- **仓位**：20 层仓，每笔买入总资金的 5%，同股持有期内
  不重复买入，持有约 252 个交易日（1 年）后卖出腾出层位。
- 历史上信号高度集中于市场低位年份（2018、2019、2021、
  2022、2024），牛市年份可能整年没有信号——这是口径本身
  的性质，需要耐心等待。

### 历史回测（样本内描述，非收益承诺）

![UniStock 公开版回测净值曲线](docs/backtest-curve.png)

上图：公开版策略净值（蓝线，400 组随机选股的中位，浅蓝为
10–90 分位带）与沪深300（灰虚线）对比，下方为回撤曲线。
策略大部分时间空仓等待，只在便宜股票扎堆的拥挤日分批买入，
净值的平台段即空仓期。

- **样本**：A 股长历史数据，信号期 2016-12 至 2026-12，
  逐日判定。
- **口径**：上述默认参数，拥挤日（入选 ≥20 只）买入，
  20 层仓、每笔 5%、持有 252 个交易日；同日候选多于
  空层时随机选取，400 组随机种子取中位数。
- **结果**：年化收益 **+19.7%**，十年累计约 **6.04 倍**，
  最大回撤 **−26.3%**。
- **局限**：未计交易费用、滑点与涨跌停无法成交的影响；
  前复权价格在极端除权情形下可能失真；参数为样本内选定，
  未来不保证重复。回撤 −26% 意味着实盘可能长时间浮亏，
  请评估自身承受能力。

## 功能

- **低估值筛选（主页）**：A 股全市场截面按上述口径筛选，
  顶部显示当日命中数与是否达成拥挤日；全部阈值在设置
  面板可调。
- **多市场行情**：中、港、日、美四市股票搜索、个股 K 线
  （日/周/月、EMA144/169 隧道、MA30）、估值分位图、
  指数卡片与指数估值分位、新闻与财报日历、收藏与隐藏。
- **回测页**：从历史信号池随机抽取信号，逐日播放信号日
  之后走势，用来直观感受筛选口径的实际表现。
- **移动端**：响应式页面 + PWA（可添加到主屏幕）；另有
  Android WebView 壳（`android/`），填写自有服务器地址
  即可使用。
- **Windows 桌面版**：PyInstaller 打包的本地服务，双击
  启动、自动打开浏览器（见下方「安装包」）。

## 快速开始

### Docker（推荐）

```bash
git clone <本仓库地址> unishare && cd unishare
cp .env.example .env        # 按需填写（公网部署务必设置 UNISHARE_PASSWORD）
docker compose up -d
# 打开 http://localhost:8765
```

首次启动是空库。生成低估值截面与多市场数据：

```bash
docker compose exec unishare python scripts/build_lv.py   # 低估值四分位截面（首次约 1–2 小时，带缓存）
docker compose exec unishare python run_daily.py          # 四市场行情数据更新
```

### 本地运行

需要 Python 3.12：

```bash
pip install -r requirements.txt
python scripts/build_lv.py --limit 50   # 先小批量冒烟
python -m uvicorn app.server:app --host 127.0.0.1 --port 8765
```

### 每日更新

收盘后定时跑批即可（示例 crontab，北京时间）：

```cron
30 16 * * 1-5 cd /path/to/unishare && python run_guarded.py CN JP >> data/run.log 2>&1
30 17 * * 1-5 cd /path/to/unishare && python run_guarded.py HK >> data/run.log 2>&1
0 8 * * 2-6  cd /path/to/unishare && python run_guarded.py US >> data/run.log 2>&1
0 18 * * 1-5 cd /path/to/unishare && python scripts/build_lv.py >> data/run.log 2>&1
```

## 配置

环境变量（见 `.env.example`）：

| 变量 | 说明 |
| --- | --- |
| `UNISHARE_PASSWORD` | 访问锁密码。留空 = 无密码（仅适合本地/内网）；公网部署务必设置 |
| `FUTU_APP_KEY` / `FUTU_ED25519_PRIVKEY_B64` | 可选。富途 OpenAPI 密钥，用于指数估值日频历史与 K 线兜底；不填自动降级到公开备用源 |
| `UNISHARE_DATA_DIR` / `UNISHARE_WEB_DIR` / `UNISHARE_ASSETS_DIR` | 可选。打包版用，覆盖数据/前端/静态资源目录 |
| `UNISHARE_PORT` | Windows 桌面版端口，默认 8765 |

筛选阈值等用户设置保存在浏览器 localStorage，不在服务端。

## 安装包

打 tag 后 GitHub Actions 自动构建并发布到 Releases：

- **Windows**：`UniStock-windows.zip`，解压后双击 `UniStock.exe`，
  本地服务启动并自动打开浏览器；数据保存在 exe 同目录 `data/`。
  本地打包：`packaging\windows\build_windows.bat`。
- **Android**：`UniStock-android.apk`，WebView 壳，首次启动填写
  自有服务器地址。源码与说明见 `android/`。

## 架构

```
app/
  server.py     FastAPI 服务：页面、行情/低估值/回测 API、访问锁
  engine.py     多市场指标计算与每日跑批
  providers.py  数据源适配（东财/腾讯/百度/Yahoo/Nasdaq/富途可选）
  indexval.py   指数估值分位（富途主源 + 蛋卷备用）
  datapack.py   手机端离线数据包
  db.py         SQLite 存储（空库自动初始化）
  config.py     全局配置
web/            前端（单页 index.html + 回测 lab.html + PWA）
scripts/
  build_lv.py   低估值四分位截面生成
packaging/      Windows 打包（PyInstaller）
android/        Android WebView 壳
```

技术栈：Python 3.12 + FastAPI + SQLite + 原生 JS 前端（无构建步骤）。
数据全部来自公开接口，接口变更或限流时对应功能会降级。

## License

MIT，见 [LICENSE](LICENSE)。
