# 黃仁勳 × 法務長 Tim Teter｜美國國會三場聽證單目錄雙向整合站

本目錄為獨立單一資料夾靜態整合網站（零外部建置、零 `../` 跨目錄相依），完整收錄 2026 年 12 月 1 日至 3 日美國國會針對輝達（Nvidia）出口管制爭議之兩篇深度導讀與三場完整雙語譯文，可整包複製或直接以此資料夾為網頁根目錄啟動預覽。

線上版：<https://lushinshang.github.io/nvidia-congress-hearings-2026/>

## 站內五頁與雙向設計

1. [index.html](index.html)：**三場交叉深度導讀**（主首頁，從 12/1 黃仁勳眾院 → 12/2 Tim Teter 眾院 → 12/3 黃仁勳參院，涵蓋 72 小時回饋鏈、七組正面對撞與合規斷層）。
2. [guide-huang.html](guide-huang.html)：**黃仁勳雙場深度導讀**（專注 12/1 眾院閉門對照 12/3 參院公開的 48 小時說詞位移、Megaspeed 與遙測盲區）。
3. [house-transcript-zh.html](house-transcript-zh.html)：**12/1 黃仁勳眾院閉門訪談 253 頁全文譯文**（140 原生＋113 OCR、337 處塗黑遮罩）。
4. [teter-transcript-zh.html](teter-transcript-zh.html)：**12/2 法務長 Tim Teter 眾院閉門訪談 183 頁全文譯文**（172 原生＋11 OCR `[2, 3, 5–11, 35, 90]`、180 處塗黑遮罩）。
5. [senate-transcript-zh.html](senate-transcript-zh.html)：**12/3 黃仁勳參院銀行委員會公開聽證 52 回合／1,527 段全文譯文**（TechPolicy.Press ASR 轉錄）。

- **全站兩層雙向互通**：
  - 所有頁面頂部皆配置一致的 5 頁切換導覽列，兩篇導讀首段亦互設快速引導卡片。
  - **錨點級反向回跳**：三場譯文頁所有曾被任一篇導讀引述的頁碼／回合卡片上方皆自動生成「`↩ 導讀引用`」膠囊按鈕，並於工具列提供「`被導讀引用`」篩選鈕，讀原文時一鍵跳回對應分析段落。

> **AI 協作、模型分工與資料邊界聲明**：本整合站由自動化 AI 工作流產製（183 頁／253 頁／52 回合繁中翻譯採 `Gemini Flash` 平行處理；三場交叉分析與三段審稿主要使用本機 `Claude Code（Sonnet）` 與早期之 Gemini Pro，**全程絕未動用 Claude Opus**；全站 12 張 SVG 皆為確定性 Python 繪製，無外部生圖），內容**未經人類專家逐句雙語校稿**，請搭配各卡片內折疊英文原文及國會原始檔案查核（Teter 檔案 SHA-256 `3e5d80f308033052c78d14124cb55d63c456ae2c3cecda0bb2070b92d8c1e442`；黃仁勳眾院 PDF SHA-256 `b9a3bc2133990fa19581e9087c138b1bc2fafb29d1ce0ea3ab0be2ac73c4e676`；參院 HTML SHA-256 `dccce68de214bf5e7b49a8f51e7c896d3fbc997fd22f9bb339f3f070e30087c5`）。

## 本機離線預覽（只需以本目錄為根目錄）

```bash
python3 -m http.server 8792 -d .
```

瀏覽 `http://127.0.0.1:8792/` 即可體驗完整站內與雙向錨點導覽。既有 `1151209_nvidia_hearings_guide/`、`1151209_nvidia_teter_cross_guide/` 與 `1151209_nvidia_transcripts/` 保持唯讀零異動。
