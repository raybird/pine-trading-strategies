# TnSovereignEngleGrangerCointegrationV6

> **TeleNexus Sovereign Trading Systems — Pine Script v6**
> Version: `v26.1127.0630` · Causal Audit: `2026-11-27 06:30 CST`

## 策略定位

**Engle–Granger 共整合 × ADF 平穩閘門 × 價差 z 復原策略**。核心移植
`mihakralj/pinescript` 的 `cointegration.pine` 兩步驟估計：

```
beta   = corr(a, b) × σa / σb
alpha  = mean(a) − beta × mean(b)
resid  = a − (alpha + beta × b)                       // step 1：長期關係
Δresid = γ × resid[−1] + ε                            // step 2：ADF 迴歸
adfT   = γ / SE(γ)   （愈負 → 殘差愈平穩 → 共整合證據愈強）
z      = (resid − SMA(resid)) / STDEV(resid)
```

原作僅以 `plot()` 顯示 ADF 統計量；主權版把 ADF 轉為**進場閘門**，
把 z 的尾端偏離與收盤復原轉為**交易證據**：

```
cointOk   = adfT[1] ≤ adfMax (−2.8) and beta[1] ≥ betaMin
long      = cointOk and z[1] ≤ −2 and z > −2 and z > z[1]
            and resid > mean[1] and daily EMA UP
short     = cointOk and z[1] ≥ +2 and z < +2 and z < z[1]
            and resid < mean[1] and daily EMA DOWN
exit      = 1.5×ATR stop / 2R target / 1R BE / |z| ≤ 0.35 / 12 根上限
```

## 與現有庫之差異

- 全庫 `grep -ril "cointegration" strategies/*.pine` **零命中**。
- `matrix_ols_stat_arb_v6` 以 `matrix` 求 OLS beta 並對價差做 z-score，
  但**沒有 ADF 殘差迴歸**，`beta` 是否真能形成平穩價差未受檢定；
  本版以 Engle–Granger 第二步 `γ/SE(γ)` 直接給出平穩性證據閘門。
- `tn_pair_corr_divergence_v6` 是**報酬價差**的 z 偏離 + 相關係數下限；
  本版是**價格水平價差**以 OLS 對沖比建構，再經 ADF 檢定，維度不同。
- TradingView `/scripts/?script_type=strategies` 可見 `Clearwater`、
  `Tide Rider`、`Meridian Bitcoin Cycle Allocator` 等策略，但受 TradingView
  House Rules 約束；本移植改以明確 MIT 授權之 GitHub 原始檔為來源
  （原作是 `indicator()`）。

## 核心邏輯

| 模組 | 實作 |
|------|------|
| Step 1 | `ta.correlation(a,b,n)` × `ta.stdev(a,n)/ta.stdev(b,n)` 得 beta；`alpha = mean(a) − beta×mean(b)`；`resid = a − (alpha + beta×b)` |
| Step 2 | `Δresid` 對 `resid[−1]` 迴歸：`γ = cov(Δr, lag r)/var(lag r)`，`SE(γ) = √(MSE/Σ(lag r−mean)²)`，`adfT = γ/SE(γ)` |
| 閘門 | `adfT ≤ −2.8`（可調）＋ `beta ≥ 0.10` ＋ `std(resid) > 0`，全部取**前根已收盤值** |
| 進場 | 前根 z 深入尾端，當根 z 向帶內復原且價差穿越自身均值；方向再由日線 EMA200 與斜率確認 |
| 出場 | ATR 硬停損 / 2R 目標 / 1R 保本 / `|z| ≤ zExit` 回中 / 12 根上限 / 選配 EOD |

## 主權化改造

| 項目 | 原作者（指標） | 主權版 |
|------|----------------|--------|
| 型別 | `indicator()`，僅繪圖 ADF 線 | 自足 v6 `strategy()`，ADF 為證據閘門 + z 復原為進場 |
| 風控 | 無 | ATR 1.5× 停損 + 2R 目標 + 1R 保本 + 12 根上限 + z 回中出場 |
| 部位 | 無 | 風險距離定倉 + 名目槓桿封頂 + `int` 落地 |
| 體制 | 無 | 日線 EMA200 方向與斜率雙閘門（前根已收盤值） |
| 流動性 | 無 | 選配 RVOL 下限 + beta / ADF fail-closed |
| 時間 | 無 | 時段 / 每日平倉 / 出場冷卻 / DD 守門 |
| 成交 | 不適用 | `process_orders_on_close=false` + `barstate.isconfirmed` |
| 宣稱 | 無 | 無（因果儀表板僅呈現狀態） |

## 非重繪契約

`beta / alpha / adfT / spreadZ / spreadMean / spreadStd` 雖逐根更新，但交易
判讀一律取 `[1]`（前一根已收盤分量）；對沖腿以同週期
`lookahead = barmerge.lookahead_off` 取得，日線 EMA 取 `lookahead_on[1]`，
即前一根已收盤日線值，標的無效時 `ignore_invalid_symbol = true` → `na`
並 fail-closed。訊號僅在已收盤 K 棒判定，成交落在下一根開盤；時間出場
使用 `immediately = true`。

## 資料合約與限制

- 主腿：OHLC 必要；對沖腿：需可用的同週期收盤序列；RVOL 開啟時需 Volume。
- 需先累積至少 `period + 1` 根樣本才能產生 ADF；新上市或低流動性標的
  在暖機期一律不進場。
- **單腿代理**：本策略只下單主腿，`beta` 僅作為共整合與方向證據，
  並未真正持有對沖腿，因此**不是市場中性套利**；價差帶以主腿價格等效
  呈現（`alpha + beta×b ± z×σ(resid)`）。
- `period` 過短會使 ADF 估計不穩定；`adfMax` 應依資產對與週期另行驗證。
- 合成 K 線（Heikin Ashi / Renko）之回測不保證有效；CFD 需確認對沖腿代號可用。

## 來源

移植自 **mihakralj/pinescript**（**MIT**，Copyright 2025 Miha Kralj）
`indicators/statistics/cointegration.pine`，branch `main`，commit
`0e91e5cfbcd5af47f0aa483fa86dcb0d5a7f471b`
（`2026-03-01T01:11:38Z`）。本庫未經獨立回測驗證，不主張任何績效。
