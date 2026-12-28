# LinkIt 7697 地衣觀測專案交接文件

## 目前狀態

- 開發板：LinkIt 7697
- Arduino CLI：`C:\Users\938202_st.tc\AppData\Local\ArduinoCLI\arduino-cli.exe`
- 開發板連接埠：`COM5`
- FQBN：`LinkIt:linkit_rtos:linkit_7697`
- 最新程式已編譯並燒錄成功。

## 最新程式

程式位置：

`C:\Users\938202_st.tc\Documents\獨立研究\linkit7697_dht11_oled\linkit7697_dht11_oled.ino`

目前版本是整合觀測程式，使用可變電阻切換兩個 OLED 畫面：環境溫度／濕度，以及照度／表面溫度。

## 整合版接線

| 元件腳位 | LinkIt 7697 |
|---|---|
| DS18B20 VCC | 3.3V |
| DS18B20 GND | GND |
| DS18B20 DATA/DQ | P2 |
| OLED SCL | P8 |
| OLED SDA | P9 |
| OLED VCC | 3.3V |
| OLED GND | GND |

DS18B20 的 DATA/DQ 與 3.3V 之間需要 **4.7kΩ 上拉電阻**。

## Arduino CLI 編譯

```powershell
& "$env:LOCALAPPDATA\ArduinoCLI\arduino-cli.exe" compile `
  --config-file "$env:LOCALAPPDATA\ArduinoCLI\arduino-cli.yaml" `
  --fqbn LinkIt:linkit_rtos:linkit_7697 `
  "C:\Users\938202_st.tc\Documents\獨立研究\linkit7697_dht11_oled"
```

## Arduino CLI 燒錄

```powershell
& "$env:LOCALAPPDATA\ArduinoCLI\arduino-cli.exe" upload `
  --config-file "$env:LOCALAPPDATA\ArduinoCLI\arduino-cli.yaml" `
  -p COM5 `
  --fqbn LinkIt:linkit_rtos:linkit_7697 `
  "C:\Users\938202_st.tc\Documents\獨立研究\linkit7697_dht11_oled"
```

## 已知注意事項

1. `D2`、`D3`、`D5` 等 ESP 風格名稱不適用於 LinkIt 7697；使用數字腳位，例如 `2`、`10`、`16`。
2. Arduino CLI 會顯示 Mediatek 官方索引網址 DNS 警告，但目前不影響本地核心的編譯與燒錄。
3. 若 OLED 顯示 `ERROR`，先檢查 DS18B20 型號、P2 接線、共地與 4.7kΩ 上拉電阻。
4. 程式使用 DS18B20 通訊協定；若感測器實際標示為 DSB1806B，需先確認它是否相容於 DS18B20 協定。
5. 先前的 DHT11／BH1750／可變電阻整合版本仍保留在同一個程式檔的歷史修改中；目前燒錄版本是 DHT11、BH1750、DS18B20 與可變電阻整合版。


## 地衣照片分布分析網頁（2026-12-14）

已完成可在瀏覽器直接開啟的單一 HTML 工具：

`C:\Users\938202_st.tc\Documents\獨立研究\地衣\地衣分布分析.html`

### 功能

- 以手機相機拍照或選取現有照片。
- 疊加可調整間距的網格，協助估算比例尺。
- 點選地衣顏色取樣，使用 HSV 顏色相似度分割地衣像素。
- 顯示地衣像素數、照片覆蓋率與標記後的分析圖。
- 輸入比例尺實際長度（公分）與照片中的比例尺長度（像素），估算地衣面積（cm²）。
- 可下載分析結果 PNG 圖片。

### 使用方式

1. 開啟 `地衣分布分析.html`。
2. 上傳照片或使用手機拍照。
3. 若照片中有尺或網格紙，量出參考長度在照片中的像素數，輸入實際長度與像素長度。
4. 點選一個或多個地衣顏色取樣。
5. 檢查綠色標記區域，再讀取覆蓋率和估計面積。

### 已知限制

- 顏色分割是估算方法，受到光線、反光、樹皮顏色和照片白平衡影響。
- 估算面積的準確度取決於比例尺像素長度是否量測正確。
- 建議以固定拍攝距離、角度和光線重複觀察，並保留原始照片。

## 顯微鏡 Webcam 量測版（2026-12-28）

網站已升級並重新部署：

`https://youchentsai55-coder.github.io/lichen-analysis/`

新增功能：

- 透過瀏覽器 `getUserMedia` 選取 USB Webcam 顯微鏡。
- 即時預覽、切換影像來源、拍攝快照。
- 在影像畫布拖曳校正比例尺，輸入已知長度（mm）。
- 量測線段長度與矩形寬高。
- 保留網格、地衣顏色分割、覆蓋率與面積估算。

注意：攝影機功能通常需要 HTTPS 或 localhost，GitHub Pages 已提供 HTTPS。瀏覽器必須允許攝影機權限。比例尺應與樣本位於同一焦平面，否則量測會有比例誤差。

### ImageJ 類量測工具更新（2026-12-28）

量測面板現已包含比例尺校正、線段、矩形、圓形、點測量及累積結果表。選擇工具後在影像上拖曳，結果會顯示像素長度與校正後的 mm 數值。地衣顏色取樣已納入同一工具選單。

### ImageJ Lite 核心分析（2026-12-28）

新增灰階閾值分割、Analyze Particles 粒子連通元件分析、粒子面積／周長／圓形度／中心位置、灰階直方圖與分析結果表。此版本聚焦地衣與一般顯微照片，尚未包含 ImageJ/Fiji 的完整 Stacks、Hyperstacks、FFT、巨集錄製及外掛系統。

### 顏色比例分析（2026-12-28）

顏色取樣後會逐一計算每個取樣顏色的像素數、占整張影像比例，以及占所有已取樣顏色的比例，結果顯示於「顏色比例」表格。
