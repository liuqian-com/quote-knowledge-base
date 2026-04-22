# 港美A股行情测试知识库

本知识库用于沉淀港股、美股、A股行情系统的测试方法、交易规则、数据模型、异常场景、线上监控和自动化方案。目标不是只列规则，而是把规则转成可执行的测试点、监控点和故障排查线索。

适用场景：
- 行情系统需求分析
- 行情接口、推送、页面、图表测试
- 多市场交易规则专项测试
- 线上行情质量监控设计
- 自动化回放、断言、异常注入设计
- 团队培训、问题复盘和知识沉淀

---

## 一、知识库结构

| 目录 | 内容 | 使用场景 |
|------|------|----------|
| 01_markets | A股、港股、美股市场知识 | 明确市场差异、交易时段、特殊规则 |
| 02_instruments | 股票、ETF、指数、基金债券、衍生品等品种 | 明确不同品种字段和规则差异 |
| 03_data_model | 主数据、Snapshot、Tick、盘口、K线、指标 | 设计字段校验、聚合校验、一致性校验 |
| 04_trading_rules | 时段、日历、竞价、涨跌停、停牌、半日市、IPO、公司行动等 | 做规则专项、状态机测试和日历测试 |
| 05_abnormal_cases | 数据异常、计算错误、时序问题、状态问题、系统故障、权限问题 | 做异常注入、故障演练、监控归因 |
| 06_test_spec | 线下、线上、一致性、性能测试规范 | 制定测试计划和上线门禁 |
| 07_monitoring | 延迟、完整性、数据质量、多源比对、告警分级 | 建设生产监控和告警体系 |
| 08_automation | 总体架构、回放、断言、异常注入、线上巡检 | 建设自动化质量平台 |
| 09_glossary | 术语表 | 统一团队沟通口径 |

---

## 二、文档索引

| 模块 | 文档 |
|------|------|
| 市场知识 | [A股](01_markets/a_stock.md)、[港股](01_markets/hk_stock.md)、[美股](01_markets/us_stock.md) |
| 证券品类 | [股票](02_instruments/stock.md)、[ETF](02_instruments/etf.md)、[指数](02_instruments/index.md)、[基金/REIT/债券](02_instruments/fund_bond.md)、[衍生品/结构性产品](02_instruments/derivatives.md) |
| 数据模型 | [证券主数据](03_data_model/instrument_master.md)、[Snapshot](03_data_model/snapshot.md)、[Tick](03_data_model/tick.md)、[OrderBook](03_data_model/orderbook.md)、[K线](03_data_model/kline.md)、[衍生指标](03_data_model/indicators.md) |
| 交易规则 | [交易时段与状态机](04_trading_rules/trading_sessions.md)、[交易日历](04_trading_rules/market_calendar.md)、[集合竞价](04_trading_rules/auction.md)、[涨跌停与价格边界](04_trading_rules/price_limit.md)、[Tick Size](04_trading_rules/tick_size.md)、[停牌/熔断/恢复](04_trading_rules/halt_resume.md)、[半日市](04_trading_rules/half_day_trading.md)、[新股上市](04_trading_rules/ipo_new_listing.md)、[公司行动与复权](04_trading_rules/corporate_actions.md) |
| 异常场景 | [数据值异常](05_abnormal_cases/data_anomalies.md)、[计算错误](05_abnormal_cases/calculation_errors.md)、[时序问题](05_abnormal_cases/sequence_issues.md)、[交易状态问题](05_abnormal_cases/state_issues.md)、[系统故障](05_abnormal_cases/system_failures.md)、[权限与行情口径](05_abnormal_cases/permission_issues.md) |
| 测试规范 | [从 0 到上线测试计划](06_test_spec/full_system_test_plan.md)、[总览](06_test_spec/overview.md)、[线下测试](06_test_spec/offline_test.md)、[一致性测试](06_test_spec/consistency_test.md)、[线上监控测试](06_test_spec/online_monitoring.md)、[性能测试](06_test_spec/performance_test.md) |
| 监控规范 | [延迟](07_monitoring/latency.md)、[完整性](07_monitoring/completeness.md)、[数据质量](07_monitoring/data_quality.md)、[多源比对](07_monitoring/cross_source.md)、[告警分级](07_monitoring/alert_levels.md) |
| 自动化方案 | [总体架构](08_automation/architecture.md)、[校验引擎](08_automation/assertion_engine.md)、[回放引擎](08_automation/replay_engine.md)、[异常注入](08_automation/anomaly_injection.md)、[线上巡检](08_automation/inspection.md) |
| 术语 | [术语表](09_glossary/terms.md) |

---

## 三、行情场景覆盖矩阵

| 场景 | A股 | 港股 | 美股 | 重点文档 |
|------|-----|------|------|----------|
| 未开盘 / 开市前 | 支持 | 支持 | 支持盘前 | 04_trading_rules/trading_sessions.md |
| 集合竞价 / 竞价阶段 | 支持 | 支持 | IPO 等场景存在 | 04_trading_rules/auction.md |
| 连续交易 / 正常盘 | 支持 | 支持 | 支持 | 01_markets |
| 午休 | 支持 | 支持 | 通常无 | 04_trading_rules/trading_sessions.md |
| 收市竞价 | 部分场景需按交易所规则 | 支持 CAS | 通常无统一 CAS | 04_trading_rules/auction.md |
| 盘前 / 盘后 | 通常不按普通股票行情处理 | 部分产品可有特殊安排 | 支持 | 01_markets/us_stock.md |
| 半日市 / 早收盘 | 通常无固定半日市 | 支持 | 支持 | 04_trading_rules/half_day_trading.md |
| 休市 / 节假日 | 支持 | 支持 | 支持 | 04_trading_rules/market_calendar.md |
| 停牌 / 复牌 | 支持 | 支持 | 支持 | 04_trading_rules/halt_resume.md |
| 熔断 / 波动暂停 | 市场规则不同 | VCM 等机制 | Market-wide、LULD | 04_trading_rules/halt_resume.md |
| 涨跌停 / 价格边界 | 重点 | 通常无统一涨跌停 | 通常无固定涨跌停 | 04_trading_rules/price_limit.md |
| Tick size | 需要校验精度 | 重点 | 需要校验精度 | 04_trading_rules/tick_size.md |
| 新股上市 | 重点 | 重点 | 重点 | 04_trading_rules/ipo_new_listing.md |
| 除权除息 / 拆合股 | 重点 | 重点 | 重点 | 04_trading_rules/corporate_actions.md |
| 低流动性 / 无成交 | 支持 | 支持 | 支持 | 05_abnormal_cases/data_anomalies.md |
| 断流 / 延迟 / 乱序 | 支持 | 支持 | 支持 | 05_abnormal_cases、07_monitoring |

---

## 四、核心验证链路

行情质量验证建议按以下链路展开：

1. 数据源接入：源数据字段、序号、时间戳、交易状态是否完整
2. 规则解析：交易日历、交易时段、证券状态、品种规则是否匹配
3. 实时加工：Snapshot、Tick、OrderBook、分时、K线、指标是否正确
4. 分发推送：接口、WebSocket、缓存、客户端收到的数据是否一致
5. 页面展示：列表页、详情页、图表、排行榜、搜索、自选是否同口径
6. 线上监控：延迟、断流、字段异常、多源偏差、状态异常是否可发现
7. 问题回放：历史数据能否复现、断言能否定位、报告能否归因

---

## 五、用例设计原则

- 每个市场至少覆盖正常交易日、休市日、半日市或特殊交易日、停牌日、除权除息日、新股日
- 每个品种至少覆盖高流动性、低流动性、高波动、无成交、异常状态样本
- 每个字段都要明确来源、公式、空值策略、展示策略和跨端一致性要求
- 所有时间判断必须带交易所时区，不使用含糊的本地时间字符串
- 所有市场规则必须支持年度日历更新和临时公告覆盖
- 所有自动化断言必须区分强失败、弱告警和需人工确认三类结果

---

## 六、推荐测试样本池

| 类型 | 样本要求 |
|------|----------|
| 核心股票 | 大盘股、中小盘、高成交、高波动、低流动性、停牌或曾停牌股票 |
| ETF | 宽基、行业、跨境、债券、商品、杠杆或反向 ETF，如业务覆盖 |
| 指数 | 大盘指数、行业指数、海外指数、波动率或主题指数 |
| 特殊日期 | 开盘日、收盘日、半日市、节前节后、夏令时切换、新股日、除权除息日 |
| 特殊状态 | 未上市、正常、停牌、复牌、退市整理、熔断、波动暂停、无成交 |
| 系统异常 | 断流、延迟、重连、乱序、重复、丢包、缓存脏读、跨节点不一致 |

---

## 七、参考来源

交易规则和交易日历会变化，知识库中的具体日期、阈值和时段应以交易所、监管机构或数据源官方说明为准。

常用来源：
- 上海证券交易所：https://www.sse.com.cn/
- 深圳证券交易所：https://www.szse.cn/
- 北京证券交易所：https://www.bse.cn/
- 香港交易所：https://www.hkex.com.hk/
- NYSE：https://www.nyse.com/
- Nasdaq Trader：https://www.nasdaqtrader.com/
- Nasdaq Market Activity：https://www.nasdaq.com/market-activity
- FINRA：https://www.finra.org/
- LULD Plan：https://www.luldplan.com/

维护建议：
- 每年交易所发布新交易日历后，更新 `04_trading_rules/market_calendar.md` 和相关测试样例
- 数据源字段或接口升级后，更新 `03_data_model` 与自动化断言
- 线上出现事故后，将根因沉淀到 `05_abnormal_cases`、`07_monitoring` 和 `08_automation`
