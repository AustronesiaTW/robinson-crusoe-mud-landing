# Robinson Crusoe Landing Page

《魯賓遜漂流記：荒島日誌》的靜態介紹網站。

Landing page 介紹遊戲的生存冒險玩法、遊戲特色、章節內容、支援語言與商店入口，並提供各語系對應的隱私權頁面。

本網站以 13 種語系提供內容，包含共用圖片素材、語系頁面、404 頁面，以及 GitHub Pages 所需的 sitemap 與 robots 設定。

首頁、隱私頁與 404 頁的來源模板存放於 repository 的 `tools/landing-templates/`，不會隨 `landing/` 發布。正式首頁與隱私頁可供索引；`404.html` 維持 `noindex`。

首頁採 B1 版面。修改 `landing/i18n/` 後執行 `node tools/build-landing-i18n.mjs`；首關文字與選項直接讀取遊戲資料，摘錄須為原文開頭。每語系的四張 WebP 放在 `landing/assets/screenshots/<語系>/`。以 `node tools/build-landing-i18n.mjs --check` 檢查產物。

13 個公開語系的新手攻略來源為 `tools/landing-guide/guide.<語系>.md`，版面模板為 `tools/landing-templates/guide-template.html`。攻略插圖使用 `landing/assets/guide/` 與首頁章節圖，尺寸由 WebP 檔頭讀取。執行同一個產生器會建立各語攻略 HTML、Markdown、sitemap 與 llms.txt；以 `node --test tools/build-landing-i18n.test.mjs` 驗證文字、配方與連結。
