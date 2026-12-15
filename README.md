# Ring Resonator Starter / 環形共振器入門專案

**Han Yu (Heidi) Wang** · Created 2026-12-14 · Text and pictures © 2026 Han Yu (Heidi) Wang, [CC BY-NC-ND 4.0](LICENSE)

[English](#english) · [繁體中文](#繁體中文)

> Source code is kept in a private repository. This page shows the design, results and limits.
> 原始碼放在私人 repo，本頁只展示設計、結果與限制。

---

## English

### What I built

A first silicon photonics chip design: a straight light guide next to a tiny
ring (10 µm radius, about one-tenth the width of a hair). I drew it as a real
chip layout file in Python with gdsfactory, then simulated which colours
(wavelengths) of light the ring traps.

**Everyday picture:** a circular race track beside a straight road. Most
colours of light drive straight past. Colours that fit the track exactly turn
in, go round and round, and get used up, so the road goes dark at those
colours.

![Chip layout: ring resonator next to a straight waveguide](images/ring.png)

### Results

![Simulated transmission spectrum with resonance dips](images/spectrum.png)

| Light coupled into the ring | Dip depth | Quality factor (Q) |
|---|---|---|
| 0.5% (about critical coupling) | −43.4 dB | ≈ 121,000 |
| 2% | −4.4 dB | ≈ 48,000 |
| 10% | −0.8 dB | ≈ 11,000 |

- The ring traps a colour every **7.97 nm**, matching the textbook formula.
- Q read off the simulated curve matches the textbook formula within about 1%.
- The deepest dip appears when the light entering the ring equals the light it
  loses each lap (critical coupling).

### Limits

- Material values (effective and group index) are typical published numbers,
  not solved from the waveguide shape.
- The link between the 0.2 µm gap and how much light enters the ring was set
  by hand, not simulated.
- Nothing was fabricated or measured. Real rings also drift with temperature
  (roughly 0.08 nm per °C in silicon), which is why chips need heaters.

### Credits

Layout built with **gdsfactory** (Joaquin Matres and contributors, MIT License);
maths and plots with **NumPy** and **Matplotlib**. Ring formula from
W. Bogaerts et al., "Silicon microring resonators," *Laser & Photonics Reviews*
6(1), 47–73 (2012).

---

## 繁體中文

### 我做了什麼

第一個矽光子晶片設計：一條直的光導旁邊放一個很小的環（半徑 10 µm，約頭髮寬度的十分之一）。我用 Python 和 gdsfactory 把它畫成真正的晶片佈局檔，再模擬這個環會抓住哪些顏色（波長）的光。

**生活比喻：** 直路旁邊有一圈環形跑道。大部分顏色的光直接開過去；剛好和跑道合拍的顏色會轉進去一直繞、被耗掉，所以直路上那些顏色會變暗。

（晶片佈局圖與光譜圖見上方英文段落）

### 結果

| 進入環的光比例 | 凹陷深度 | 品質因子（Q） |
|---|---|---|
| 0.5%（接近臨界耦合） | −43.4 dB | 約 121,000 |
| 2% | −4.4 dB | 約 48,000 |
| 10% | −0.8 dB | 約 11,000 |

- 每隔 **7.97 nm** 抓住一個顏色，和課本公式一致。
- 從模擬曲線量出的 Q 值和課本公式相差約 1% 以內。
- 當「進入環的光」等於「每圈損失的光」時凹陷最深（臨界耦合）。

### 限制

- 材料數值（有效折射率、群折射率）是常見文獻值，不是從波導形狀算出來的。
- 0.2 µm 間距和「進入環的光比例」之間的關係是手動設定，沒有模擬。
- 沒有實際製作或量測。真實的環會隨溫度飄移（矽約每 °C 0.08 nm），所以晶片上需要加熱器。

### 致謝

佈局使用 **gdsfactory**（Joaquin Matres 與貢獻者，MIT 授權）；計算與繪圖使用 **NumPy** 和 **Matplotlib**。環形共振器公式出自 W. Bogaerts 等人，"Silicon microring resonators," *Laser & Photonics Reviews* 6(1), 47–73 (2012)。
