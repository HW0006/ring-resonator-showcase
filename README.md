# Ring Resonator Starter / 環形共振器入門專案

**Han Yu (Heidi) Wang** · Created 2026-12-14 · Text and pictures © 2026 Han Yu (Heidi) Wang, [CC BY-NC-ND 4.0](LICENSE)

[English](#english) · [繁體中文](#繁體中文)

---

## English

### What I built

A silicon photonics chip design: a tiny ring next to a straight light guide,
drawn as a real chip layout and simulated to see which colours of light the
ring traps.

**Everyday picture:** a circular race track beside a straight road. Most
colours of light drive past. Colours that fit the track exactly go round and
round and get used up, so the road goes dark at those colours.

![Chip layout](images/ring.png)

### Result

![Simulated spectrum](images/spectrum.png)

The simulation matches textbook theory closely.

### Limits

Simulation only: some material values were assumed, and nothing was
fabricated or measured.

### Where this is going

A ring that works on paper is the easy part. The hard part, and where I want
to work, is **how it fails in real life** and how to catch that before a chip
ships. My background is clinical nursing, where catching failures early is the
whole job. I'm bringing that habit to photonics reliability.

### Talk to me

Design files and code are private. If you work in silicon photonics, test or
reliability, leave me a message in
[Discussions](https://github.com/HW0006/ring-resonator-showcase/discussions).

### Credits

Built with gdsfactory (Joaquin Matres and contributors), NumPy and Matplotlib.
Theory from W. Bogaerts et al., *Laser & Photonics Reviews* (2012).

---

## 繁體中文

### 我做了什麼

一個矽光子晶片設計：直的光導旁邊放一個很小的環，畫成真正的晶片佈局，並模擬這個環會抓住哪些顏色的光。

**生活比喻：** 直路旁邊有一圈環形跑道。大部分顏色的光直接開過去；剛好和跑道合拍的顏色會轉進去一直繞、被耗掉，所以直路上那些顏色會變暗。

### 結果

模擬結果和課本理論高度吻合。

### 限制

只有模擬：部分材料數值是假設的，沒有實際製作或量測。

### 接下來的方向

在紙上做出能運作的環是簡單的部分。困難、也是我想投入的部分，是**它在真實世界怎麼壞掉**，以及如何在晶片出貨前把問題抓出來。我的背景是臨床護理，及早發現問題本來就是護理的核心。我把這個習慣帶進光子元件的可靠度。

### 聯絡我

設計檔和程式碼不公開。如果你在矽光子、測試或可靠度領域，歡迎到 [Discussions](https://github.com/HW0006/ring-resonator-showcase/discussions) 留言。

### 致謝

使用 gdsfactory（Joaquin Matres 與貢獻者）、NumPy 和 Matplotlib。理論出自 W. Bogaerts 等人，*Laser & Photonics Reviews*（2012）。
