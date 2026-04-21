# 术语表

## Snapshot

某一时刻的完整行情快照，通常包含最新价、涨跌幅、成交量、盘口摘要、交易状态和更新时间。

## Tick

逐笔成交明细，用于重建分时、K线和校验 Snapshot。

## OrderBook

买卖盘深度信息，通常指五档、十档或全量盘口。

## K线

按时间周期聚合后的行情结果，包括 open、high、low、close、volume、amount 等字段。

## 分时

按交易日内时间序列展示的价格和成交量走势，通常由成交或快照聚合得到。

## Tick Size

最小价格变动单位。港股不同价格区间通常对应不同 tick size。

## Trading Session

交易阶段，例如盘前、集合竞价、连续交易、午休、收市竞价、盘后、收盘。

## Regular Session

正常交易时段。美股通常指 09:30 - 16:00 美东时间。

## Extended Session

扩展交易时段，通常指美股盘前和盘后。

## Pre-market

盘前交易时段。美股常见为 04:00 - 09:30 美东时间。

## After-hours

盘后交易时段。美股常见为 16:00 - 20:00 美东时间。

## Auction

竞价阶段，通过集中撮合形成价格，包括 A股集合竞价、港股开市前和收市竞价等。

## CAS

Closing Auction Session，港股收市竞价时段。

## Half-Day Trading

半日市，指交易所按正常交易日开市但提前收盘的特殊安排。

## Market Calendar

交易日历，用于判断交易日、休市日、半日市、特殊时段和临时公告。

## Halt

停牌或交易中断，证券暂时不可交易或暂停普通交易。

## Resume

复牌或恢复交易。

## Circuit Breaker

熔断机制，市场或证券价格波动达到阈值后触发交易暂停或限制。

## LULD

Limit Up / Limit Down，美股个股波动限制机制。

## VCM

Volatility Control Mechanism，港股市场波动调节机制。

## Price Limit

涨跌停或价格限制。A股常见，港股和美股通常不使用统一固定涨跌停。

## Prev Close

昨收，是涨跌额、涨跌幅、振幅和涨跌停价的重要基准。

## Corporate Action

公司行动，包括分红、派息、送股、配股、拆股、合股、代码变更、退市等。

## Ex-dividend

除息，证券价格和昨收可能因现金分红进行调整。

## Ex-right

除权，证券价格和股本可能因送股、配股、转增等进行调整。

## Split

拆股，股数增加、单股价格相应下降。

## Reverse Split

合股，股数减少、单股价格相应上升。

## Forward Adjustment

前复权，以当前价格为基准调整历史价格。

## Backward Adjustment

后复权，以历史价格为基准调整未来价格。

## IOPV

Indicative Optimized Portfolio Value，ETF 参考净值或实时估算净值。

## NAV

Net Asset Value，基金净值。

## Spread

买卖价差，通常为卖一价减买一价。

## Bid

买价或买盘。

## Ask

卖价或卖盘。

## Lot Size

交易单位或每手股数。

## Trading Status

交易状态，例如正常交易、停牌、休市、收盘、盘前、盘后。

## Quote Status

行情状态，例如实时、延时、无权限、断流、降级。

## Entitlement

行情权限，用于判断用户是否可查看实时、延时、深度、逐笔等数据。

## Delayed Quote

延时行情，相比实时行情存在固定或动态延迟。

## Cross-source Comparison

多源比对，用不同数据源或链路比较行情字段，发现偏差。

## Replay

回放，使用历史行情数据重现问题或执行回归。

## Anomaly Injection

异常注入，主动制造非法值、延迟、断流、乱序、状态错误等场景验证系统能力。

## P0 / P1 / P2

告警等级。P0 通常代表大面积或严重用户影响，P1 代表核心功能或持续异常，P2 代表局部或低影响异常。
