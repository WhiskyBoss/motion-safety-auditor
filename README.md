# 動態安全稽核 Motion Safety Auditor

分析動畫參數（類型、位移、面積、速度、振盪頻率、縮放、旋轉、閃爍）的前庭不適風險，參照 WCAG 2.3.3／2.3.1／2.2.2 給出評分與問題清單，自動產生 reduced-motion 降級版本與 `prefers-reduced-motion` CSS，並可預覽原始／降級效果。

- 單一自包含 `index.html`，零外部相依，zh-Hant 介面。
- 核心邏輯經 `window.__app` 暴露（riskScore / audit / reducedVersion / generateCSS）。

## 免責聲明
非營利教育用途。風險評分為示意／教學模型，**非醫療建議**，不能取代前庭功能評估或專業無障礙稽核。
