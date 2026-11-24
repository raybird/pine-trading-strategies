# TnSovereignKamaEfficiencyRegimeV6

> **TeleNexus Sovereign Trading Systems — Pine Script v6**
> Version: `v26.1125.0630` · Causal Audit: `2026-11-25 06:30 CST`

## 策略定位

**KAMA 效率比率自適應趨勢策略**：移植 Kaufman Adaptive Moving Average 的核心
平滑係數：

```
ER = |src − src[n]| / Σ|src − src[1]|            (n 根效率比率)
sc = [ER × (fastAlpha − slowAlpha) + slowAlpha]²
KAMA_t = KAMA_t−1 + sc × (src_t − KAMA_t−1)
```

`ER→1`（定向效率高）時 `sc` 趨近快 EMA 係數，`ER→0`（震盪）時趨近慢 EMA
係數。進場以**快慢雙 KAMA 交叉**為方向證據，要求 `ER ≥ erMin`（預設 0.20）
與快線斜率同向，抑制低效率盤整中的交叉噪音。

## 與現有庫之差異

- 全庫 `grep -ril "kama|efficiency ratio" strategies/*.pine` **零命中**。
- `TnSovereignMaConfluenceV6` 的 EMA／SMA／WMA／RMA／HMA 為固定或線性
  權重平均；`TnSovereignAdaptiveRegimeV6` 以 ATR 百分位切換狀態；
  `TnSovereignAtrBandRatchetTrendV6` 以 ATR 棘輪帶定義風險。
  本策略屬**效率比率導出之二次方平滑係數**維度，三者皆不同。
- TradingView 當日可見 `Clearwater | Efficiency-Adaptive Trend Strategy`
  （3 小時前，ER + KAMA-style 基線）及 `Kalman Frontier`，但受 TradingView
  House Rules 約束；本移植改以明確 MIT 授權之 GitHub 原始檔為來源。

## 核心邏輯

```
[kFast, ER] = kamaEr(src, erLen, 2/(fastLen+1), 2/(slowLen+1))
[kSlow, — ] = kamaEr(src, slowKamaLen, 2/(erLen+1), 2/(slowLen+1))

long  = ER ≥ 0.20 and ta.crossover(kFast, kSlow) and kFast > kFast[1]
          and daily EMA UP
short = ER ≥ 0.20 and ta.crossunder(kFast, kSlow) and kFast < kFast[1]
          and daily EMA DOWN (選配)
exit  = 2.0×ATR stop / 2.5R target / 1R BE / 12 根上限
```

日線 EMA200 取 `request.security(..., "1D", ..., lookahead_on)[1]`，
即前一根已收盤日線值，並要求 EMA 斜率同向；標的無效時 `na` → fail-closed。

## 主權化改造

| 項目 | 原作者（指標） | 主權版 |
|------|----------------|--------|
| 型別 | `indicator()`，無交易決策 | 自足 v6 `strategy()`，雙 KAMA 交叉 + ER 下限 + 斜率為進場證據 |
| 風控 | 無 | ATR 2.0× 硬停損 + 2.5R 目標 + 1R 保本 + 12 根上限 |
| 部位 | 無 | 風險距離定倉 + 名目槓桿封頂 + `int` 落地 |
| 體制 | 無 | 日線 EMA200 方向與斜率雙閘門（前根已收盤值） |
| 流動性 | 無 | 選配 RVOL 下限 |
| 時間 | 無 | 時段 / 每日平倉 / 出場冷卻 / DD 守門 |
| 成交 | 不適用 | `process_orders_on_close=false` + `barstate.isconfirmed` |
| 宣稱 | 無 | 無（因果儀表板僅呈現狀態） |

## 非重繪契約

所有進場／出場訊號僅於已收盤 K 棒判定；日線序列一律取**前一根已收盤**
日線值並帶 `ignore_invalid_symbol = true`。時間出場使用
`immediately = true` 以貼近「收盤出場」語意。

## 資料合約

- Price：必要（OHLC）。Volume：僅 RVOL 開啟時需要。OI／參考標的：不需要。
- CFD-safe；合成 K 線（Heikin Ashi / Renko）之回測不保證有效。

## 來源

移植自 **mihakralj/pinescript**（MIT，Copyright 2025 Miha Kralj）
`indicators/trends_IIR/kama.pine`，branch `main`，commit
`0e91e5cfbcd5af47f0aa483fa86dcb0d5a7f471b`（`2026-03-01T01:11:38Z`，
`alignment w quantalib`）。本庫未經獨立回測驗證，不主張任何績效。
