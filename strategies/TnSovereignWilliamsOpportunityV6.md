# TnSovereignWilliamsOpportunityV6

> **TeleNexus Sovereign Trading Systems — Pine Script v6**
> Version: `v26.1201.0635` · Causal Audit: `2026-12-01 06:35 CST`

## 策略定位

**Williams %R 極端區機會窗回升策略**：將 Williams %R 的極端讀數視為「機會
窗」而非立即訊號。當 %R 進入極端區（多頭 `%R ≤ zone`；空頭
`%R ≥ 100 − zone`）即開啟一個機會窗並鎖定窗口極值，只有在價格與 %R 自極值
**雙雙回升且轉向**時才成立 Recovery 進場，避免在下跌／上漲途中「接刀」。

```
%R       = 100 × (close − lowest(low,n)) / (highest(high,n) − lowest(low,n))
zoneStart = %R 進入極端區，且距上次同向極端棒 > 3 根、距上次接受起點 ≥ episodeGap
xExt      = 窗口內 %R 極值；pExt = 窗口內價格極值（方向正規化）
recovery  = (%R − xExt) ≥ wrRecovery 且 close 離 pExt ≥ priceRecovery×ATR
            且 %R 上升、close 上升 → 多頭 setup（空頭鏡像）
```

另備三種替代定義：`Early in zone`（區內即回升）、`Confirmation after exit`
（出區後收盤突破出區錨定極值）、`Higher-low retest`（出區後 %R 拉回再轉）。

## 與現有庫之差異

- 全庫以 Williams %R 為**單一進場證據**者為零命中；`grep -il "williams"` 僅
  命中 `TnSovereignCommodityPulseMatrixV6`，該處 %R 僅為六類評分矩陣中的一
  個因子，並非「極端區機會窗 → 自極值回升」的狀態機。
- `RsiMeanReversionSovereignV6` 為 RSI 穿越 30/70 + 布林帶觸邊的裸反轉；
  `TnSovereignZScoreReversionV6` 為統計 z 尾端；`TnSovereignKeltnerV6` 為
  通道突破。本策略屬**Williams %R 極端區多模型回升**維度，與上述皆不同。

## 核心邏輯

```
long  = longSide.setupEv  and not bothFire and ADX ≤ maxAdx and 紀律閘門
short = shortSide.setupEv and not bothFire and ADX ≤ maxAdx and 紀律閘門
exit  = 2.0×ATR stop / 2.0R target / 1R BE / 12 根上限 / 選配 EOD 平倉
```

狀態機以 UDT `Side` 維護每個方向的 `lastZoneBar / startBar / xExt / pExt /
exitBar / anchor`，多空各自獨立鏡像運行；同根多空同時觸發時以 `bothFire`
跳過，避免方向歧義。

## 主權化改造

| 項目 | 原作（evaluation harness） | 主權版 |
|------|----------------------------|--------|
| 型別 | v6 `strategy()`，固定 horizon 量測、無真實停損 | 自足 v6 `strategy()`，機會窗狀態機 + 真實風控 |
| 風控 | 僅時間出場，無停損 | ATR 2.0× 硬停損 + 2.0R 目標 + 1R 保本 + 12 根上限 |
| 部位 | `percent_of_equity` 固定 | 風險距離定倉 + 名目槓桿封頂 + `int` 落地 |
| 體制 | `trendDir` 僅記錄、不過濾 | 選配 ADX 區間上限（預設 30），避免強趨勢逆勢 |
| 流動性 | Data Contract 標示不需要量能 | 選配 RVOL 下限 |
| 時間 | 無時段／冷卻／DD | 時段 / 每日平倉 / 出場冷卻 / 最大回撤守門 |
| 成交 | `process_orders_on_close` 預設 | `process_orders_on_close=false` + `barstate.isconfirmed` |
| 量測 | 內建 horizon 報酬表 + Pine Logs + Williams 區出場基準 | 全部移除（非交易邏輯），改為因果儀表板 |
| 宣稱 | 無 | 無（不主張任何績效） |

## 非重繪契約

所有訊號僅於已收盤 K 棒（`barstate.isconfirmed`）判定；`process_orders_on_close
= false`，進場於下一根開盤成交。原作之 horizon 量測表使用未來 K 棒計算
MFE/MAE，屬事後統計而非交易訊號，已完整移除，避免未來資訊污染。

## 資料合約

- Price：必要（OHLC）。Volume：僅 RVOL 開啟時需要。OI／參考標的：不需要。
- CFD-safe；合成 K 線（Heikin Ashi / Renko）之回測不保證有效。

## 來源

移植自 **casoon/pine-scripts**（MIT，Copyright 2026 WavesUnchained）
`strategies/kestrel_opportunity_lens/kestrel_opportunity_lens_strategy.pine`
（Kestrel Opportunity Lens v0.2.0，Build 2026-11-17），commit
`1a38ac4e9b43714d9a415bdd1fd9bfb07cc53f96`。本版僅取其 Williams %R 機會窗
訊號狀態機並主權化為真實交易策略；本庫未經獨立回測驗證，不主張任何績效。
