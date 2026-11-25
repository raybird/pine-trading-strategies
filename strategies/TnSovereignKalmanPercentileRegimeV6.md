# TnSovereignKalmanPercentileRegimeV6

> **TeleNexus Sovereign Trading Systems — Pine Script v6**
> Version: `v26.1126.0630` · Causal Audit: `2026-11-26 06:30 CST`

## 策略定位

**卡爾曼均值 × 實測分位數厚尾帶均值回歸策略**。核心移植
`NQ-stats-MX/kalman-percentile-bands` 的兩層估計：

```
d1    = src − src[1]
vol   = √EWMA(d1²)
km_t  = km_t−1 + [ (P_t−1+Q) / (P_t−1+Q+R) ] × (src_t − km_t−1)
Q     = qr × clamp(vFast/vSlow, 0.5, 3.0)² ,  R = 1
z     = (src − km) / vol
bandU = km[1] + percentile(z, 95)[1] × vol[1]
bandL = km[1] + percentile(z, 5)[1]  × vol[1]
```

`percentile` 採 `ta.percentile_linear_interpolation` 的**實測內插分位數**，
不假設常態分配，因此厚尾與偏斜被保留；分位帶隨 vol 即時伸縮，但分量
一律取前一根已收盤值，避免當根尖峰撐開自己的帶。

## 與現有庫之差異

- 全庫 `grep -il "kalman" strategies/*.pine` 僅命中
  `TnSovereignDealerGammaDriftV6` 的一句註解，**沒有任何卡爾曼狀態遞推**。
- 既有 `TnSovereignZScoreReversionV6` 以 VWAP σ 偏離配 ATR 百分位；
  `adaptive_vol_regime_sovereign_v6` / `tn_sovereign_katana_flow_v6`
  以 ATR 或通道寬度百分位切換體制；`tn_chandelier_flip_radar_v6`
  用 `pd.percentile_linear_interpolation` 於 ATR 通道。三者皆非
  「價格標準化 z 的實測分位帶 + 卡爾曼公允均值」。
- TradingView `/scripts/?script_type=strategies` 可見 `Kalman Frontier`
  與 `Clearwater` 等策略，但受 TradingView House Rules 約束；本移植
  改以明確 MIT 授權之 GitHub 原始檔為來源（原作是 `indicator()`）。

## 核心邏輯

```
tailLong  = percentrank(z, 500)[1] ≤ 5 and z[1] < 0
reclaimLong  = close[1] < bandL and close > bandL
               and close > close[1] and z > z[1] and km > km[1]

tailShort = percentrank(z, 500)[1] ≥ 95 and z[1] > 0
reclaimShort = close[1] > bandU and close < bandU
               and close < close[1] and z < z[1] and km < km[1]

long  = tailLong  and reclaimLong  and daily EMA UP
short = tailShort and reclaimShort and daily EMA DOWN (選配)
exit  = 1.5×ATR stop / 2R target / 1R BE / 8 根上限
```

日線 EMA200 取 `request.security(..., "1D", ..., lookahead_on)[1]`
（前一根已收盤值）並要求斜率同向，標的無效時 `na` → fail-closed。

## 主權化改造

| 項目 | 原作者（指標） | 主權版 |
|------|----------------|--------|
| 型別 | `indicator()`，僅繪圖與表格 | 自足 v6 `strategy()`，尾端定位 + 收盤復原 + 均值斜率為進場證據 |
| 風控 | 無 | ATR 1.5× 硬停損 + 2R 目標 + 1R 保本 + 8 根上限 |
| 部位 | 無 | 風險距離定倉 + 名目槓桿封頂 + `int` 落地 |
| 體制 | 無 | 日線 EMA200 方向與斜率雙閘門（前根已收盤值） |
| 流動性 | 無 | 選配 RVOL 下限 |
| 時間 | 無 | 時段 / 每日平倉 / 出場冷卻 / DD 守門 |
| 成交 | 不適用 | `process_orders_on_close=false` + `barstate.isconfirmed` |
| 宣稱 | 無 | 無（因果儀表板僅呈現狀態） |

## 非重繪契約

分位數與卡爾曼均值雖逐根更新，但進場使用的 `bandU / bandL / qU[1] /
qL[1] / vol[1] / km[1]` 全數為前一根已收盤分量；訊號僅在已收盤 K 棒
判定，成交落在下一根開盤。日線序列一律取**前一根已收盤**日線值並帶
`ignore_invalid_symbol = true`。時間出場使用 `immediately = true`。

## 資料合約

- Price：必要（OHLC）。Volume：僅 RVOL 開啟時需要。OI／參考標的：不需要。
- 分位窗預設 500 根，低流動性或新上市標的需先累積足夠樣本；
  CFD-safe；合成 K 線（Heikin Ashi / Renko）之回測不保證有效。

## 來源

移植自 **NQ-stats-MX/kalman-percentile-bands**（MIT，
Copyright 2026 NQ-stats-MX）`kalmanpercentilebands.pine`，branch `main`，
commit `ee1c39fa20f8b8296678aba8f21f7c35d31d45a9`
（`2026-10-12T18:32:00Z`）。本庫未經獨立回測驗證，不主張任何績效。
