# awesome-claude-trading（Claude 量化交易课程＋工具包）

- 来源：用户分享仓库链接（2026-12-09）；仓库 https://github.com/RitOnchain/awesome-claude-trading ；作者 RitOnchain（Venus），伴随站 hft.md / quants.md
- 核实（2026-12-09）：1.5k stars / 241 forks；代码 MIT、文字 CC BY 4.0；有 DISCLAIMER.md
- 状态：观望。仓库 2026-12-08 才上线，仅 3 次提交、2 位贡献者，1.5k 星主要来自作者在 X 的推广，未经长期检验；先存档，过段时间看维护情况再说

## 是什么

免费开源的量化交易「课程＋工具包」，以 Claude / Claude Code 为主轴，不是单纯清单：

- 44 篇策略笔记：股票 20、多资产 7、商品 3、货币 4、期权波动率 3、加密 3、微观结构/HFT 4；每篇固定格式 idea → why → rules → how it fails → 原始论文
- 13 个可执行 Python 回测（动量、均值回归、配对、趋势、风险平价、60/40、加密动量、carry、突破、做市、资金费率套利、波动率目标、双动量），离线可跑，缺数据时用合成数据兜底
- code/qtlib.py：1000+ 行共享工具库（yfinance 加载、Sharpe/Sortino/最大回撤、含佣金/滑点/价差的真实成本模型、Kelly/波动率目标仓位），已打开核对，是实代码
- Claude 部分：100 个交易提示词（claude/prompts.md）、研究工作流（idea → spec → backtest → walk-forward → paper → live）、CLAUDE.md 模板、5 个 slash command（/learn /explain /backtest /quiz /critique）、安全护栏（guardrails.md：先 paper trading、最小资金、每日最大亏损、每周复盘、每季再验证）
- MCP 清单 20+：TradingView、Polygon、Yahoo Finance、Binance、Coinbase、Deribit、Hyperliquid、CCXT、Interactive Brokers、Alpaca、Freqtrade、Backtrader、vectorbt、Lean、Nautilus Trader 等
- 回测陷阱专章：12 个 pitfalls、前视偏差、过拟合、幸存者偏差、交易成本、walk-forward、regime change、data snooping；风险章：仓位管理、Kelly、回撤
- tools/brokers-and-apis.md：券商/交易所逐项标费率（Alpaca 免费零佣金、Binance 0.1%、Deribit 期权 taker 0.05%、Hyperliquid taker 0.035% 等）与数据 API 清单；另有 paid-tools 与 free-alternatives 对照

## 风险与注意

- 无保证获利话术，免责声明齐全，这点干净；伴随站有付费电子书 The Claude Quant Playbook（未标价），属正常变现；未见明确联盟链接标识（未逐一检查全部外链）
- 真正风险在用法：仓库收录可直连实盘的 MCP（IBKR、Binance 等）与资金费率套利、做市、延迟套利等高风险策略，跳过 paper trading 直接实盘风险极高——其自身护栏文件亦如此警告
- 非 Anthropic 官方项目（README 已声明）

## 用法定位

当学习地图 + 回测脚手架用成色够；不当作能赚钱的系统。
