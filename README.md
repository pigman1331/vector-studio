# 精細向量描圖工作室

把 PNG / JPG 點陣圖轉成乾淨的 SVG 向量圖。全部運算都在瀏覽器裡（你的 CPU / 顯示卡）進行，圖片不會上傳。

- 描圖引擎：Potrace（WebAssembly）＋ CIELAB 分色、次像素邊緣判定、幾何校正
- AI 前處理：Real-CUGAN（bilibili，MIT）透過 TensorFlow.js 在本機執行
- 匯出：SVG / PDF / AI / EPS / DXF / PNG
