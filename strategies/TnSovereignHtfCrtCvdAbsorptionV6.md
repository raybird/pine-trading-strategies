# TnSovereignHtfCrtCvdAbsorptionV6

> **TeleNexus Sovereign Trading Systems — Pine Script v6**
> Version: `v26.1130.0646` · Causal Audit: `2026-11-30 06:46` CST (UTC+8)

## 策略定位

**HTF CRT 結構 × CVD 背離 × 成交量 Z 吸收** 三閘門反轉／延續策略。主權化移植
`grzegorzkowalskigk-jpg/GEKO_tradingview` 的 `geko_strategy.pine`（MIT，
Copyright 2026 Grzegorz Kowalski）。原作以 CRT 三燭型態搭配 CVD 背離與
absorption 兩個 confluence，並附波動度定倉；本版保留「結構＋訂單流」的
因果次序，但重寫風險、時序與守門層。

```
C1 = HTF 前一區間   C2 = HTF 上一根掃蕩   C3 = HTF 最近已收盤反轉
多頭 CRT : C2L < C1L and C1L < C3C <= C1H
空頭 CRT : C2H > C1H and C1H > C3C >= C1L
```

訂單流兩道獨立證據：

```
bullPct = (C - L) / (H - L)
barDelta = volume × bullPct − volume × (1 − bullPct)
CVD     = Σ barDelta                         （Never / Day / Week 重置）
BullDiv = price lower-low 但 CVD higher-low（樞軸右側確認）
BearDiv = price higher-high 但 CVD lower-high
Abs     = volumeZ ≥ z且 body/range ≤ b且 |barDelta|/volume ≥ d
```

進場：CRT 成立後，價格先突破 C1 中線再回測中線且收盤站回（或選 C3 收盤），
並要求所選變體的 div／abs 方向一致。

## 與現有庫之差異

- `TnSovereignIctM1CrtSniperV6` 的 CRT 是 H1 區間 + M15 BOS/CHOCH + 未接合
  FVG/OB 的 ICT 堆疊；本版不以 FVG/OB 作為確認，而以**體積比例 CVD 背離**
  與**小實體高量吸收**兩道計量訂單流證據取代。
- `TnSovereignVolumeDeltaV6` 已有 delta 背離 + 200 EMA，但沒有 HTF CRT 結構，
  也沒有成交量 Z 小實體吸收約束。
- `tn_footprint_imbalance_v6` 依賴 `request.footprint()` POC 失衡；
  本版只用通用 OHLCV，不限定足跡圖訂閱。
- 全庫 `grep -ril "absorb|吸收"` 在策略本體無以吸收為進場閘門之實體。
- TradingView `/scripts/?script_type=strategies`（Open-source only，2026-11-30
  查詢）所見多為 EMA/MACD/ORB/S/R 突破，且受 House Rules 限制；本移植來源
  為具明確 MIT 授權之 GitHub 原始檔。

## 核心邏輯

| 模組 | 實作 |
|------|------|
| CRT | `request.security(..., [high[2],low[2],high[1],low[1],close[1],atr[1],time[1]], lookahead_off)`；三燭型態＋選配前日高/低掃蕩 |
| 進場 | 突破 C1 中線→回測中線→收盤站回；型態最多等待 24 根；停損置於 C2 掃蕩極值外 `slBuffer×HTF ATR` |
| CVD | 實體比例買賣量差累積；`ta.pivothigh/low` 右側確認的價格/CVD 新奇異背離，需落在 `divLookback` 內 |
| 吸收 | `volumeZ ≥ 1.5` + `|body|/range ≤ 0.50` + `|delta|/volume ≥ 0.40`；同向且在新鮮窗內 |
| 變體 | `CRT Only` / `CRT + Div` / `CRT + Abs` / `A++`（兩者皆需） |
| 出場 | TP1 50% @2R → 停損移至進場價 → TP2 @3R；另含 ATR 結構停損、16 根上限、EOD、反向 CRT 平倉 |
| 守門 | 日線 EMA200 方向＋斜率、RVOL、NY 時段、3 根冷卻、20% DD、名目槓桿 2× |

## 主權化改造

| 項目 | 原作者 GEKO | 主權版 |
|------|-------------|--------|
| 時序 | `process_orders_on_close=true`，HTF 取當根 | 全數取前根已收盤值，`lookahead_off`、`false`、`barstate.isconfirmed` |
| 回測窗 | 硬編碼 2024–2030 | 移除 |
| 定倉 | risk% + vol targeting + 美元上限 + 整數合約 | risk% + 名目槓桿封頂 + 期貨整數地板 + 冷卻/DD |
| 體制 | 無日線方向閘門 | 日線 EMA 方向與斜率雙閘門 |
| 風控 | TP1/TP2/BE | 保留兩段出場，補最長持倉、EOD、反向訊號平倉 |
| 面板 | 勝率/PF/淨利/期望值等績效宣稱 | 僅因果狀態（CRT／div／abs／EMA／RVOL／DD） |
| 警示 | 純文字 alert | 選配標準 JSON Webhook |
| 來源 | 波動度年化估算、stats 表 | 移除，暖機期不被 NaN 污染 |

## 非重繪契約

HTF CRT 以 `high[2]/low[2]/high[1]/low[1]/close[1]` 在 `request.security`
**內部**取前兩根／前一根 HTF 已收盤燭，並以 `htfTime` 變化判定新 HTF；
日線 EMA 取 `[1]`、`[2]`；PDH/PDL 取 `[1]`。背離樞軸以
`ta.pivothigh/low(..., len, len)` 右側確認，CVD 取 `cumDelta[len]`。
所有交易判讀在 `barstate.isconfirmed` 下進行，`process_orders_on_close=false`
使成交落在下一根開盤。`lookahead_off` 與 `ignore_invalid_symbol=true`
全程套用，標的或時框無效時 fail-closed。

## 資料合約與限制

- 需 OHLCV；RVOL 必須有可靠 volume。無 volume 的 CFD／部分外匯標的會被
  `rvolOk=false` 擋下（建議關閉 RVOL 或改用有量能的連續契約）。
- `crtTf` 必須大於或等於圖表時框才有 HTF 意義；小於圖表時框會使 C1/C2/C3
  落在同一根或重複值，策略自然不進場。
- 實體比例 delta 是**K 棒內近似**，不是逐筆成交 delta；Abs 與 Div 僅為
  統計代理，不代表真實被動流動性吸收。
- 原名單一腿下單，無跨標的對沖；不同于 GEKO 原始 futures 1M 資本設定，
  本版初始資本 100,000 且佣金 0.02%，實盤前需依標的重新校準。
- 未經獨立回測驗證，文件不主張任何勝率、Profit Factor 或報酬。

## 來源

移植自 **grzegorzkowalskigk-jpg/GEKO_tradingview**（**MIT**，Copyright (c) 2026
Grzegorz Kowalski）`geko_strategy.pine`，branch `main`，原始檔宣告
`//@version=6` 與 `strategy('GEKO Strategy', ...)`。查詢日期：2026-11-30
（CST）。本庫未經獨立回測驗證，不主張任何績效。
