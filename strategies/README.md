# Strategies Catalog

TeleNexus 旗下所有已實體化的 Pine Script v6 策略，按技術邏輯分類。

---

## Sovereign Core（主權核心，13）

| 策略 | 說明 |
|------|------|
| `tn_multi_audit_sovereign_v6` | 多維因果審計主權系統 |
| `tn_multi_factor_sovereign_v6` | 多因子主權策略 |
| `tn_session_sovereign_v6` | 時段規訓主權策略 |
| `tn_sovereign_audit_v6` | 因果審計主權系統 |
| `tn_sovereign_mtf_dual_layer_v6` | 雙層 MTF 主權策略 |
| `tn_sovereign_mtf_trend_v6` | MTF 趨勢主權策略 |
| `tn_sovereign_v6` | 基礎主權交易框架 |
| `tn_universal_sovereign_v6` | 通用型主權規訓策略 |
| `TnSovereignMtfIntradayV6` | 多時框因果對位日內策略 |
| `TnSovereignMtfViopV6` | MTF VIOP，時序審計特徵 |
| `TnSovereignMultiCausalityV6` | 三層因果共振趨勢追蹤 |
| `TnSovereignSessionQuantV6` | 時空對位開盤區間突破策略 |
| `TnSovereignHFTEngineV6` | 機構級 HFT 機率評分引擎 |

## Trend & Momentum（趨勢與動量，25）

| 策略 | 說明 |
|------|------|
| `MtfTrendSovereignV6` | 多時框趨勢主權 |
| `TnSovereignIndiaCcfNiftyV6` | 印度 NSE 客製匯流期貨（RS 相對強度 + SuperTrend/EMA/MACD/RSI/ADX 匯流 + 選擇權 OI 確認 + 兩段式 50/50 金字塔 + CE/PE 模擬對沖），移植自 jayadevrana/pinescript-custom-confluence-futures-strategy-v6 |
| `TnSovereignCalendarSwingV6` | 日曆（星期）排程擺盪策略（進場日/出場日曆法驅動 + 方向開關 + 選配 ATR Bracket），移植自 JoelPasapera/Strategies-in-Pine-Script-v6 |
| `tn_sovereign_katana_flow_v6` | 雙平滑範圍濾波器 (Twin Range Filter) 趨勢策略 |
| `tn_sovereign_vamo_v6` | VAMO 波動調整動量振盪器 |
| `tn_triple_momentum_sovereign_v6` | 三重動量主權策略 |
| `TnSovereignAdxTrendV6` | ADX 趨勢強度審計 + ATR 風險對位 |
| `TnSovereignHMAV6` | 雙重 HMA 對位 + 成交量能量審計 |
| `TnSovereignMacdV6` | MACD + 動能斜率審計 + 200 EMA 過濾 |
| `TnSovereignOptimizedTrendV6` | 多尺度 EMA 交叉 + 成交量因果過濾 |
| `TnSovereignScalpingProV6` | 4 模式風險縮放 Scalping 策略 |
| `TnSovereignSupertrendV6` | 多維趨勢地板 (200/50 EMA) 超級趨勢 |
| `TnSovereignSupertrendVolV6` | Supertrend ATR + 成交量放大確認 |
| `TnSovereignTripleEmaV6` | 5/13/34 EMA 對位 + 200 EMA 全球地板 |
| `TnSovereignVAMOStrategyV6` | VAMO 波動調整動量策略（完整版） |
| `TnSovereignVortexV6` | 渦流極性審計 + 200 EMA 過濾 |
| `tn_wavetrend_v4_v6` | WaveTrend v4 波動交易策略 |
| `tn_smooth_trend_radar_v6` | 雙平滑超級趨勢 + 樞軸拒絕雷達 |
| `TnSovereignMaRelationshipV6` | MA 關係診斷引擎（單一市場參考 MA 十型 + 六維診斷 0-100【Trend/Respect/Extension/Compression/Acceleration/Exhaustion】+ 歷史 Respect 互動品質統計 + 關係振盪器 -100..+100 + 11 態狀態引擎 + 七家族事件【Pullback 拉回 / Compression Release 壓縮釋放 / Do-Not-Chase / Exhaustion / Break / Divergence / Turn】+ 順勢入場【拉回 + 動量釋放】+ MA 錨定 ATR 停損 + 波動尖峰出場 + Break-Even + 完整濾網），移植自 casoon/pine-scripts (WavesUnchained) Market-Average Relationship Engine v1.2.0 |
| `TnSovereignDonchianPullbackV6` | Donchian 突破拉回策略（Donchian 通道突破確立趨勢狀態 → 價格拉回通道中線進場【state-based 多空狀態機 + 防重複進場 Flag】+ 通道上下緣 TP/SL bracket + 可選 Fixed R:R + EMA 趨勢地層 + Session/測試窗過濾），移植自 Ahmed-GoCode/Quant-Edge-Indicators (Donchian Pullback) |
| `TnSovereignXauUsdOpt5mV6` | XAU/USD 優化 5 分鐘策略（EMA 交叉 + BB/RSI 匯流 + 精選 UTC 時段 + ATR Bracket + Max-Hold），移植自 Paulaustin3977/OANDA-XAUUSD-Optimized-5m |
| `TnSovereignMaConfluenceV6` | MA 交叉匯流策略（EMA/SMA/WMA/RMA/HMA 五型 + HTF 趨勢 + RSI/ADX/Vol/Session 堆疊過濾 + ATR/百分比雙風險引擎），移植自 Viprasol-Tech/pine-script-strategy |
| `TnSovereignCommodityPulseMatrixV6` | 商品/期貨六類別多時框評分矩陣（Flow/Mom/Trend/Vol/Struct/Div 跨 TF1/TF2/TF3 標準化 → 總分 + Heat Score 0-1 → Breakout/Pullback/Continuation 三家族入場狀態機 → ATR+成交量品質閘門 + Final Gate 證據計數 → A-Setup 分級 + Early Reversal 候選 + Diamond Zones 語境圖層 → ATR SL 與 TP1/TP2/TP3 三段停利 + 單一 stop level 保本防競態），移植自 casoon/pine-scripts (WavesUnchained) Commodity Pulse Matrix v4.2.1 |
| `TnSovereignAtrBandRatchetTrendV6` | ATR 單向棘輪帶趨勢追蹤（EMA(21) 基底 + ATR(10)×2 單向棘輪支撐／阻力帶 → 收盤越帶即停損反手 → 趨勢中回測 EMA 基底再進場 → 帶緣即真實盤中停損 + R 倍數停利 → 風險距離定倉（syminfo.pointvalue 風險金額 ÷ 停損距離）並以槓桿名目封頂 + HTF 偏見閘門 + 時段/每日平倉紀律 + JSON Webhook），移植自 loctai/pinescript (MIT) trend_following.pine |
| `TnSovereignKamaEfficiencyRegimeV6` | KAMA 效率比率自適應趨勢（ER=｜src−src[n]｜/Σ｜src−src[1]｜→ sc=[ER×(快α−慢α)+慢α]² 之 Kaufman 自適應平滑 → 快慢雙 KAMA 交叉 + ER 下限 + 快線斜率確認 → ATR 2.0× 停損 / 2.5R 目標 / 1R 保本 / 12 根上限 + 風險距離定倉與槓桿封頂 + 日線 EMA200 方向與斜率閘門 + RVOL/時段/冷卻/DD + JSON Webhook），移植自 mihakralj/pinescript (MIT) KAMA |

## Mean Reversion & Oscillator（均值回歸與振盪指標，29）

| 策略 | 說明 |
|------|------|
| `RsiMeanReversionSovereignV6` | Bollinger + RSI 均值回歸 |
| `tn_stoch_causal_divergence_v6` | Stochastic 因果背離與結構審計 |
| `TnSovereignCCIV6` | 雙重 CCI 對位 + 200 EMA 趨勢地板 |
| `TnSovereignCMOV6` | CMO 動能背離 + 極端區域審計 |
| `TnSovereignFisherV6` | 費雪轉換極性審計 + 200 EMA 過濾 |
| `TnSovereignReversalEngineV6` | 流動性掃蕩與分形熵值反轉引擎 |
| `TnSovereignRsiAtrV6` | RSI 動能門檻 + ATR 動態風險管理 |
| `TnSovereignSTCV6` | 謝夫趨勢週期 + 200 EMA 過濾 |
| `TnSovereignStochCausalDivV6` | 隨機指標因果背離 + 熱力學相位規訓 |
| `TnSovereignStochV6` | 隨機指標區域審計 + 200 EMA 過濾 |
| `TnSovereignVwapRegimeV6` | VWAP Regime 偏差策略 |
| `TnSovereignVWAPV6` | 動態錨定 VWAP + 標準差通道均值回歸 |
| `TnSovereignWaveTrendV20` | WaveTrend 熱力學反轉 |
| `v6_stochastic_divergence` | 隨機指標背離 (v6 移植) |
| `TnSovereignStochDivergenceV6` | Stoch + MACD 雙重背離偵測 |
| `TnSovereignZScoreReversionV6` | Z-Score 波動率反轉（Session VWAP + 耗竭 K 線 + ATR 百分位體制），移植自 Prat617/strategic |
| `TnSovereignPDHPDLFadeV6` | 前日高/低均值回歸反轉（PDH/PDL + VWAP 偏見 + Swing Stop），移植自 Prat617/strategic |
| `TnSovereignIBMeanReversionV6` | IB 均值回歸反轉（日型分類 + 延伸區 Fade + MA 濾網），移植自 Prat617/strategic |
| `TnSovereignContraPivotStFadeV6` | 樞軸 SuperTrend 反向（Fade）策略（Pivot PP ST band + Touch/Reversal/Both 觸發 + ORB/ADX/ATR/EMA 過濾 + 金字塔），移植自 jayadevrana/pinescript-contra-pivot-supertrend-fade-strategy |
| `TnSovereignBtcMtfMeanRevV6` | BTC 多時框超保守均值回歸（1m/5m ADX 區間 + 5m RSI/EMA 中性帶 + 影線篩選 + 每日虧損護欄 + Dashboard），移植自 JusticeWiz/btc-mean-reversion-bot |
| `TnSovereignVwapPullbackV6` | VWAP 拉回 Dip-Buy（RTH/每日錨定 VWAP 公平值線掛單限價買入 + 1H EMA 趨勢偏見 + VWAP 斜率方向閘門 + A+ 強趨勢/ATR 拉伸品質 + 時窗 + 0.5×ATR 停損 + R:R 目標 + 掛單取消狀態機），移植自 jchi18/ote-tradingview |
| `TnSovereignConnorsRsiV6` | Connors R2 短期均值回歸（2-Period RSI 極端超賣<10 買點 + 長週期 SMA/EMA/RMA 趨勢過濾【預設 200】+ RSI 回升 >70 出場 OR 最大持倉 K 線數【預設 3，原版參數】+ 多空獨立開關 + 可選 RVOL 爆量確認 + 可選 ATR 落地 Stop），移植自 Ahmed-GoCode/Quant-Edge-Indicators (Larry Connors 2-Period RSI Strategy) |
| `TnSovereignOscDivZonesV6` | 振盪器背離區間（RSI/CCI/MFI 三引擎各自 STDEV 3σ 動態區間【zone = SMA ± σ×zDeviation + ATR 自適伸縮】→ pivot 背離偵測【price HH+osc LH / LL+osc HL】→ 收盤穿越 zone 外緣才成立（非重繪）→ convergence 同向背離計數【1~3】+ 200 EMA 趨勢地板 + ATR corridor 造波濾網 + 0.75R~1.5R Bracket + Trailing + JSON Webhook），移植自 casoon/pine-scripts (WavesUnchained) Oscillator Divergence Zones v1.2.2 |
| `TnSovereignRsiStateDivConfluenceV6` | RSI-50 狀態機 + 隱藏背離三重匯流（RSI 中性線三拍狀態機【穿越→遠離≥buffer→重測→State 3】+ pivot 隱藏背離確認【價位 HL＋RSI LL 多 / 價位 LH＋RSI HL 空】+ 30-bar 失效重置 + 三重可切換匯流濾網【EMA touch / Fib 0.5–0.618 黃金回撤帶 / Ichimoku Kumo 觸雲或雲側】+ Swing SL + R:R bracket + 單方向開關 + JSON Webhook），移植自 moonyroy/trust-me-bro-strategy |
| `TnSovereignCapitulationExhaustionV6` | 投降式耗竭反轉（深度定位【距 VWAP/布林下緣/前日低點/24 根低點/96 根低點 五項 OR】+ 耗竭證據【RSI≤41.1 / Stoch K≤35.7 / 單根報酬 Z≤−0.79 / 收盤復原位置 / 量能流動性 / 價量動能 Z 上限】+ 體制閘門【ADX 帶 / ATR 相對值帶 / 4H 與日線方向仲裁】→ 棘輪停損（2.20 ATR 與進場後最高點 0.82 ATR 取近者）+ ATR 目標 5.40 + VWAP 復原/RSI 高檔/動能見頂/持倉上限 多重出場 + 風險距離定倉與槓桿封頂 + JSON Webhook；原作者之 SciPy 事後標籤與最佳化日期窗已全數刪除），移植自 jnaggud/quant-research-lab (MIT) capitulation sleeve |
| `TnSovereignIbsMeanReversionV6` | IBS 內部 K 棒強度均值回歸（IBS=(close−low)/(high−low) 低檔進場 + 收盤低於「N 日高點 − k×平均真實區間」拉回帶 + 原作者之前日高點出場 → 主權化補 ATR 硬停損 / R 倍數停利 / 1R 保本 / 持倉上限 + 風險距離定倉與槓桿封頂 + 日線 EMA 體制 + RVOL 閘門 + JSON Webhook），移植自 Aitradingroom/ai-trading-room (MIT) IBS Mean Reversion |
| `TnSovereignLaguerreRsiRegimeV6` | Laguerre RSI 低延遲體制策略（四階 Laguerre 全通 IIR 級聯 L0..L3 + 相鄰級差 cu/cd 重構 RSI + gamma 阻尼 + LRSI 穿越 0.2/0.8 進場 + L0>L1/L0<L1 級聯斜率確認 → 主權化補 ATR 硬停損 / R 倍數停利 / 1R 保本 / 8 根上限 + 風險距離定倉與槓桿封頂 + 日線 EMA200 方向與斜率雙閘門【前根已收盤值】+ RVOL / 時段 / 每日平倉 / 冷卻 / DD 守門 + JSON Webhook），移植自 mihakralj/pinescript (MIT) LRSI: Laguerre RSI |
| `TnSovereignKalmanPercentileRegimeV6` | 卡爾曼均值 × 實測分位數厚尾帶均值回歸（局部水平卡爾曼濾波 km + 波動自適應 Q=qr×clamp(vFast/vSlow)² → z=(src−km)/vol → ta.percentile_linear_interpolation 取 5/95 內插分位帶，不假設常態且保留厚尾偏斜 → 前根 percentrank 落在 ≤5 / ≥95 尾端 + 當根收盤重返分位帶 + km 斜率確認 → ATR 1.5× 停損 / 2R 目標 / 1R 保本 / 8 根上限 + 風險距離定倉與槓桿封頂 + 日線 EMA200 方向與斜率雙閘門【前根已收盤值】+ RVOL / 時段 / 每日平倉 / 冷卻 / DD + JSON Webhook），移植自 NQ-stats-MX/kalman-percentile-bands (MIT) Kalman Percentile Bands |
| `TnSovereignWilliamsOpportunityV6` | Williams %R 極端區機會窗回升（%R 進入極端區【多 ≤ zone / 空 ≥ 100−zone】開啟機會窗並鎖定窗口極值 → 自極值回升【%R 回升 ≥ wrRecovery、收盤離極值 ≥ priceRecovery×ATR、雙雙轉向】成立 Recovery 進場，另備 Early in zone / Confirmation after exit / Higher-low retest 三種替代定義 → ADX 區間上限 + RVOL / 時段 / 每日平倉 / 冷卻 / DD 紀律 → ATR 2.0× 停損 / 2.0R 目標 / 1R 保本 / 12 根上限 + 風險距離定倉與槓桿封頂 + JSON Webhook），移植自 casoon/pine-scripts (MIT, WavesUnchained) Kestrel Opportunity Lens 訊號狀態機並主權化為真實交易策略 |

## Volatility & Breakout（波動率與突破，26）

| 策略 | 說明 |
|------|------|
| `adaptive_vol_regime_sovereign_v6` | 百分 rank 自適應波動率切換系統 |
| `tn_asymmetric_swing_v6` | 不對稱波段策略 |
| `tn_compression_expansion_v6` | ATR 壓縮 → 膨脹突破 |
| `tn_sovereign_donchian_v6` | 成交量驗證 Donchian 突破 |
| `TnSovereignAdaptiveRegimeV6` | ATR 波動率狀態切換 + 壓縮擴張 + 假突破過濾（PineGen-AI 融合） |
| `TnSovereignAdaptiveRiskRegimeV6` | ATR 波動體制與動態 SL/TP 調整 |
| `TnSovereignBbBreakoutV6` | Bollinger 突破 + Keltner 擠壓 + 成交量審計 |
| `TnSovereignBreakoutConfluenceV6` | 突破共鳴策略 |
| `TnSovereignChandelierV6` | Chandelier 止損 + 200 EMA 趨勢 |
| `TnSovereignDonchianV6` | 唐奇安通道突破 + 時序執行規訓 |
| `TnSovereignGapFillOpeningRangeV6` | 跳空填補與開盤區間突破 |
| `TnSovereignKeltnerV6` | Keltner 通道突破 + ADX 動能過濾 |
| `TnSovereignOrbMultiV6` | 多模型 ORB 開盤區間突破 |
| `TnSovereignThermodynamicBreakoutV20` | 熱力學膨脹突破策略 |
| `TnSovereignThermodynamicSqueezeV20` | 熱力學擠壓膨脹策略 |
| `TnSovereignVolumeProfileScalpV6` | Volume Profile 精準 scalp |
| `tokyo_breakout_v6_refined` | 東京時段突破策略 |
| `TnSovereignOrbMultiSessionV6` | 多時段開盤區間突破 |
| `TnSovereignDonchianBreakoutV6` | 唐奇安通道突破 |
| `tn_adaptive_risk_regime_v6` | 自適應風險體制突破 |
| `tn_chandelier_flip_radar_v6` | 5 級趨勢 + ATR 追蹤反轉雷達 |
| `tn_pinegen_vol_exp_fake_break_v6` | 波動擴張 + 假突破過濾 (PineGen 移植) |
| `tn_pinegen_vol_switch_regime_v6` | 波動體制切換 (PineGen 移植) |
| `tn_opening_range_magnet_v6` | 開盤區間磁鐵效應策略（OR High/Low 磁鐵 + 價格漂移回測 + NR7/缺口過濾），移植自 biagDev/nq-magnet-framework |
| `TnSovereignNqOprBreakoutV6` | NQ NY 時段 OPR 突破策略（可配置區間 + RSI/EMA 選擇性過濾 + 擺動止損 + 每日一單止損紀律），移植自 jcornierfra/TradingView_Strategy_JCO_OPR_Breakout |
| `TnSovereignPineFlowOrbV6` | HTF EMA + DMI/ADX 趨勢強度 ORB 突破（權益風險 ATR 倉位 + 兩層獲利 1.5R/3.0R + 風險限制），移植自 loveyuanfandj-glitch/pineflow-v6 |

## Market Structure & Price Action（市場結構與價格行為，39）

| 策略 | 說明 |
|------|------|
| `AdvancedSwingStrategyV6` | 進階波段策略（精簡版） |
| `fvg_orderblock_sovereign_v6` | FVG + 訂單塊對位 |
| `smc_matrix_sovereign_v6` | SMC 矩陣主權策略 |
| `smc_sovereign_v6` | 聰明錢概念 (SMC) 主權化 |
| `tn_sovereign_adv_swing_v6` | 主權進階波段 |
| `tn_sovereign_darvas_v6` | 自動化 Darvas 箱體規訓 |
| `tn_sovereign_fibonacci_v6` | 結構性 Fibonacci 回撤系統 |
| `tn_sovereign_ichimoku_v6` | Ichimoku 主權策略 |
| `tn_sovereign_ict_smc_v6` | ICT/SMC 融合主權策略 |
| `tn_sovereign_market_structure_v6` | 市場結構主權策略 |
| `tn_sovereign_mtf_swing_v6` | 多時框擺動高低點與 CHoCH 偵測指標 |
| `TnSovereignAdvancedSwingV6` | 多維時序對位進階波段 |
| `TnSovereignFlowZoneV6` | 波動率突破與多層流動性匯流區 |
| `TnSovereignImbalanceConfluenceV6` | FVG + 訂單失衡多維匯流 |
| `TnSovereignMarketStructureV20` | 市場結構 + 熱力學策略 |
| `XauusdIntradayTrendPullbackV6` | 黃金日內趨勢拉回 |
| `ZzcCorridorSovereignV6` | 擠壓偵測 + Wyckoff 審計波段走廊 |
| `ZzcMarketStructureSovereignV6` | ZZC 波段結構主權策略 |
| `TnSovereignVeinReversalV6` | 靜脈反轉 + 流動性掃蕩 |
| `tn_melgo_sequence_v6` | Melgo 序列結構策略 |
| `tn_value_area_rejection_v6` | 價值區拒絕策略 |
| `TnSovereignIctComboV6` | ICT 組合策略 |
| `TnSovereignIctSmcComboV6` | ICT/SMC 融合組合策略 |
| `TnSovereignIctSurgicalV20` | ICT 外科手術式 V20 策略 |
| `TnSovereignIctV6` | ICT 核心策略 |
| `TnSovereignMultiConfluenceV6` | ICT 多重匯聚主權框架 |
| `TnSovereignSMCV6` | SMC 主權策略 |
| `tn_pinegen_lvn_reject_accept_v6` | LVN 拒絕/接受 (PineGen 移植) |
| `TnSovereignPowerOfThreeV6` | PO3 三相位引擎（Accumulation→Manipulation→Distribution），移植自 FEELS Power of Three v1.5 |
| `tn_ifvg_cisd_double_confirm_v6` | IFVG（反轉 FVG）+ CISD（結構破壞）雙重確認入場，移植自 aleks-drozy/fyp-trading-strategy |
| `TnSovereignIBVWAPConfluenceV6` | IB+VWAP 品質評分匯流（10 分制 IB 寬度 + 延伸 + 拒絕 K 線 + VWAP 接近度 + 動態口數），移植自 Prat617/strategic |
| `TnSovereignGoldIBRetracementV6` | 黃金 IB 突破拉回（IB 範圍 % 過濾 + 突破偵測 + 回撤入場 + 成交量確認），移植自 Prat617/strategic |
| `TnSovereignPineFlowIctFvgV6` | 三層 ICT 執行模型（4H→15m→1m 確定性 FVG + 流動性掃蕩 + MSS/CISD 階梯確認），移植自 loveyuanfandj-glitch/pineflow-v6 |
| `TnSovereignIctM1CrtSniperV6` | ICT/SMC M1 狙擊（CRT 範圍 + M15 BOS/CHOCH + 未接合 FVG/OB PI 引擎 + Premium/Discount + Break Even），移植自 thesenegalesehitch/Pine-Script |
| `TnSovereignIctLsReversalV6` | ICT 流動性掃蕩反轉（HTF 結構偏見 → BSL/SSL 流動性池【Swing/EQ/PD/PW】→ 穿越回穿掃蕩 → 位移 → MSS/CHoCH → FVG 回撤入場 → 對向流動性 TP；10 態狀態機 + 非重繪契約），移植自 pranay123-stack/Tradingview_Pinescript_Strategy |
| `TnSovereignZoneFlowV6` | 樞軸區間 Break-and-Retest 紐約盤尖形策略（Pivot-Zone 自動整併區間 → POI/OTE 0.618-0.705/Mitigation 0.705-0.786/1.272 目標 → HTF 30m 結構偏見 → 微樞軸突破 3-bar 回踩窗 + 拒絕K線品質確認 → Regime Score 0-100【ADX·0.35+ATR·0.20+斜率·0.25+方向效率·0.20】＋ Location Score【寬度·0.35+新鮮度·0.30+R:R·0.35】→ NY 時段引擎【RTH 09:30-16:00/午餐尺規/暖機/跳空隔離】→ PT1/PT2 兩段平倉 + 15:55 強制平倉；Lunch Shadow 診斷模式），移植自 anirudh-annamaneni/tradingview-indicators (SPX_ZoneFlow_Validation v2.0) |
| `TnSovereignSnrQmrRnsV6` | 多時框 SNR/QMR/RNS 共流感合策略（W/D/H4/H1 四時框 SNR 支撐阻力區【樞軸影線外緣 + 實體內緣 + freshness】→ Quasimodo 三樞軸型態【Low→High→Low2 破低 → 收盤站回 High1 = BUY 區，賣方對稱】→ RNS 翻轉再生【實體收線 mitigate → 舊支→新阻】→ MSNR 共感計數【新鮮·未破·重疊區 + Min TF 門檻】+ W/D Open 偏見 + RNS 吞噬/針棒確認 + LTF【H1/M30/M15】結構縮停 + 1:5 R:R + 權益% 倉位 + JSON Webhook），移植自 cuci1995/msnr-qmr-rns-strategy |
| `TnSovereignReversalScoreV6` | 流動性掃蕩反轉評分斜坡（Score A→H 逐級評分：① Relational Sweep 穿越再回收【swing ± buffer】② ATR corridor 常態帶 ③ HTF EMA 200/50 趨勢地 ④ BOS 結構確認 ⑤ Wave-Trend MOM 9×12 動量對位 → 每關升一級 → minEntryGrade【E~H】+ Quality Cap 門檻 + EMA 退火 Signal Capacitor 防過度交易 + 0.75R SL/1.5R TP Bracket + Trailing + 1-R loss barrier + JSON Webhook），移植自 casoon/pine-scripts (WavesUnchained) Reversal Engine Score v1.6.1（與已存在之 TnSovereignReversalEngineV6 分形熵版互為強化對） |
| `TnSovereignNySmtIfvgV6` | NY 股市 Killzone ICT 三段式（09:35-11:00 ET 時段紀律 + 每 session 限單 + 15:55 強制平倉 → HTF 收線 EMA+結構偏見【request.security [1]/[2] 非重繪】＋ VWAP 對齊 → 跨資產 SMT Divergence 武裝【pivothigh/low 右側確認 + 主/關標的掃流動性背離 + 拒絕收線 + 25-bar 有效窗】→ FVG 反轉為 IFVG【ATR 0.15 門檻 + 0.45 實體位移】→ 反轉後回測觸及才進場 → Swing SL + 1R 部停 60% + 0.05R 保本鎖 → 1:2/1:3/靜止流動性 1.5R-3R 跑者），移植自 Rakeshks7/ict-ny-smt-ifvg-pine-v6 |

## Volume & Order Flow（成交量與訂單流，17）

| 策略 | 說明 |
|------|------|
| `footprint_entropy_sovereign_v6` | 訂單流熵值分析 |
| `footprint_explorer_v6` | 實體買賣壓力感知 |
| `footprint_liquidity_sweep_v6` | 足跡圖流動性獵取 |
| `liq_sweep_dynamic_regime_v6` | 動態體制流動性掃蕩 |
| `LiquidityTransferEngine_v6` | 機構流動性抓取與 DOL |
| `of_imbalance_matrix_map_v6` | 訂單流失衡矩陣地圖 |
| `stacked_imbalance_sovereign_v6` | 堆疊失衡主權策略 |
| `tn_footprint_imbalance_v6` | 足跡圖失衡偵測 |
| `TnSovereignFootprintPOCV6` | 足跡圖 POC 突破 + 機構意圖審計 |
| `TnSovereignVolumeDeltaV6` | 累積 Delta 背離偵測 + 200 EMA 過濾 |
| `volume_profile_matrix_v6` | 自適應成交量分佈矩陣 |
| `TnSovereignLiquidityHuntV6` | 流動性獵取 + 機構位移確認 |
| `TnSovereignViopSessionV6` | VIOP 時序審計時段策略 |
| `tn_liquidity_sovereign_v6` | 4 層因果對位流動性審計 |
| `TnSovereignLiquidityMagnetV6` | 機率評分流動性磁鐵引擎（四維權重 + Pool 排名），移植自 FEELS Liquidity Magnet v1.6.4 |
| `TnSovereignIctVpContinuationV6` | ICT 量價輪廓延續（確定性 VP 直方圖【POC/VAH/VAL/HVN/LVN】→ 價值接受 → BOS → 位移 → FVG 回撤延續入場 → 部分平倉 + Runner），移植自 pranay123-stack/Tradingview_Pinescript_Strategy |
| `TnSovereignHtfCrtCvdAbsorptionV6` | HTF CRT × CVD 背離 × 成交量 Z 吸收（C1 區間→C2 掃蕩→C3 反轉，中線突破回測進場 + 實體比例 delta 樞軸背離 + 高量小實體吸收雙確認 + ATR 結構停損 / TP1 50%@2R / BE / TP2@3R / 16 根上限 + 風險定倉與槓桿封頂 + 日線 EMA 雙閘門 + RVOL/時段/冷卻/DD + JSON Webhook），移植自 grzegorzkowalskigk-jpg/GEKO_tradingview (MIT) |

## Deep Reinforcement Learning（深度強化學習，1）

| 策略 | 說明 |
|------|------|
| `TnSovereignNeuraRLV6` | Dueling DQN + Prioritized Experience Replay + 雙網路架構 |

## Matrix & Machine Learning（矩陣與機器學習，12）

| 策略 | 說明 |
|------|------|
| `causal_backtracking_v6` | 因果回溯策略 |
| `causal_matrix_weights_v6` | 因果權重演算矩陣 |
| `knn_matrix_ml_v6` | KNN 矩陣 ML（替代實作） |
| `matrix_knn_ml_v6` | 矩陣 KNN 鄰近演算法 |
| `matrix_ols_stat_arb_v6` | 矩陣 OLS 統計套利 |
| `ml_matrix_ensemble_v6` | ML 矩陣集成系統 |
| `monte_carlo_risk_matrix_v6` | 蒙地卡羅風險模擬矩陣 |
| `TnSovereignEntropyCausalityV6` | Transfer Entropy 因果策略 |
| `TnSovereignLorentzianV6` | Lorentzian 分類 + 多維特徵因果審計 |
| `TnSovereignTopologicalSutureV6` | 拓撲連接性策略 |
| `TnSovereignSimilarMarketStatesV6` | 歷史相似態 k-NN 交易重播（四維正規化特徵 RSI/動量/EMA 距離/相對波動 → 同設定歷史鄰居 → 以相同停損與持有期重播成 R 倍數 → 均值下界（扣 1 SE）> 成本 + 安全邊際且有利比例達標才進場 + 風險距離定倉 + 槓桿封頂 + JSON Webhook），移植自 casoon/pine-scripts (MIT, WavesUnchained) Similar Market States v1.1.0 |
| `TnSovereignEngleGrangerCointegrationV6` | Engle–Granger 共整合（滾動 corr×σ 比求對沖比 beta → OLS 殘差 spread → Δresid 對 lag 迴歸之 ADF t=γ/SE(γ) 平穩閘門 → spread z 尾端偏離後收盤復原進場 → ATR 1.5× 停損 / 2R 目標 / 1R 保本 / z 回中 / 12 根上限 + 風險定倉 + 槓桿封頂 + 日線 EMA 雙閘門 + RVOL/時段/冷卻/DD + JSON Webhook；單腿代理非市場中性），移植自 mihakralj/pinescript (MIT) Cointegration |

## Multi-Agent, Swarm & Macro（多智能體、蜂群與宏觀，14）

| 策略 | 說明 |
|------|------|
| `dynamic_sharpe_voting_v6` | 動態 Sharpe 投票 |
| `federated_consensus_sovereign_v6` | 聯邦共識主權投票 |
| `federated_swarm_voting_v6` | 聯邦蜂群投票 |
| `macro_modeling_sovereign_v6` | 宏觀環境狀態機 |
| `momentum_swarm_sovereign_v6` | 多資產動能輪動 |
| `multi_agent_of_ensemble_v6` | 多代理人集成訂單流 |
| `sentiment_macro_sovereign_v6` | 情緒宏觀主權策略 |
| `swarm_modular_executor_v6` | 蜂群模組化執行器 |
| `TnSovereignLiquidityMatrixV6` | 適應性宏觀錨定矩陣 |
| `TnSovereignSignalForgeV20` | 7 因子適應性集成 |
| `TnSovereignSignalForgeV6` | ML 驅動多模型主權 |
| `tn_pair_corr_divergence_v6` | 配對相關性背離偵測 |
| `TnSovereignCrowdSentimentConsensusV6` | 群眾情緒共識（9 因子加權投票【EMA/Supertrend/ADX 體制/斜率/WaveTrend/StochRSI/背離/RS/ATR】→ 門禁矩陣【RVOL/波動帶/追價距離】→ CNN 風格 7 組分 Fear & Greed 量表【erf 近似常態 CDF】→ 群眾擁擠阻擋【極度貪婪禁多/極度恐慌禁空】+ VIX 平靜濾網 → 風險距離定倉 + 名目槓桿封頂 + 反向訊號出場 + ATR 停損 + JSON Webhook；原版 invalid symbol 錯誤修補、日頻序列去重繪、FG 時框錯配修正），移植自 kdricha0602/kernal-cipher (MIT) |
| `TnSovereignDealerGammaDriftV6` | Dealer Gamma 造市者避險體制漂移（前日 CBOE VIX/VIX3M 期限結構代理 dealer 正 gamma + VIX9D/VIX 短期壓力否決 → 13:00 ET 且 RTH VWAP 上方進場 → ATR15 停損 / 2.5R 目標 / 1R 保本 / 持倉上限 / 15:55 ET 平倉；移除原版 FOMC 硬編碼日期表，補風險定倉 + 槓桿封頂 + 日線 EMA + RVOL + JSON Webhook），移植自 Open-Source-Edge/everything (MIT) Shield Battery |

## Optimization & Portfolio（優化與組合，7）

| 策略 | 說明 |
|------|------|
| `adaptive_risk_matrix_v6` | 2D 矩陣環境感知風險自適應調節 |
| `markowitz_portfolio_sovereign_v6` | Markowitz 最小變異組合 |
| `multi_asset_corr_hedging_v6` | 多資產相關性避險 |
| `multilateral_sovereign_corr_v6` | 多邊主權相關性 |
| `tn_max_sharpe_sovereign_v6` | 最大 Sharpe 比率優化 |
| `volatility_regime_sovereign_v6` | 波動率體制策略 |
| `yield_spread_sovereign_v6` | 美債收益率差監測 |

## DCA & Webhook（DCA 網格與 Webhook 橋接，2）

| 策略 | 說明 |
|------|------|
| `TnSovereignDcaWebhookV6` | DCA 網格引擎 + BBW 波動率過濾 + JSON Webhook 輸出（獵取自 ggamer5555） |
| `TnSovereignOptionStructureRouterV6` | 選擇權結構路由器（四證據波動率體制引擎【ATR 百分位 + BB 寬度百分位 + ADX 趨勢強度 + 區間位置】→ 結構仲裁【跨式 / 跨式價差 / 牛CALL價差 / 熊PUT價差 / 鐵鷹】→ 多腳訂單負載建構【target/size/product/trade/order/validity/option/expiry/width/wing/leg/multiLeg≤10 腳/riskLimits】→ 事件券商 key=value 負載 + 標準 JSON Webhook 雙通道 + 受限風險代理部位回測 + 到期日封鎖 + 每日筆數/冷卻/時段濾網），移植自 stocks-developer/autotrader-tradingview-lib (MPL-2.0) StocksDeveloperAlerts + long-straddle |

## PropFirm / Challenge（自營與挑戰賽，2）

| 策略 | 說明 |
|------|------|
| `TnSovereignPropFirmUltraV6` | 三層風控自營防禦與完整 SMC 引擎 |
| `TnSovereignIctSniperV6` | Prop Firm ICT 狙擊生存模式（BSL/SSL 掃蕩 + 位移 FVG + Phase 風險縮放 + 每日虧損保護 + 權益風險倉位），移植自 thesenegalesehitch/Pine-Script |

## Signal Quality & Fakeout Prevention（信號品質與假突破預防，7）

| 策略 | 說明 |
|------|------|
| `tn_fakeout_signal_quality_v6` | 4 層信號品質過濾器（成交量 + HTF 趨勢 + ATR 波動帶 + 條形結構），移植自 trugurpala/pinescriptv6 |
| `tn_sovereign_fakeout_v6` | 4 層因果審計與假突破過濾 |
| `TnSovereignFakeoutConfirmedV6` | 假突破確認策略 |
| `TnSovereignFakeoutFilterV6` | 假突破過濾策略 |
| `TnSovereignFakeoutV6` | 主權假突破偵測 |
| `tn_fakeout_filter_v6` | 4 層信號品質評分過濾 |
| `tn_fakeout_sovereign_v6` | Enum 狀態機因果假突破審計 |

## Core Library & Utility（核心庫與工具，5）

| 策略 | 說明 |
|------|------|
| `EMA_Bars_v6` | EMA + 時間出場策略 |
| `lib_sovereign_logic_v6` | 主權邏輯庫（過濾器 + 風險對位組件） |
| `template_v6` | 策略模板 |
| `TnSovereignAliceV6` | Alice 5 法台股策略 |
| `triple_confirmation_sovereign_v6` | 三重確認主權策略 |

---

*策略總數：197（v26.1127.0630 更新）*
