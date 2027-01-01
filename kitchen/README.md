# 廚房・LGS模組化

- 正式網址：https://kitchen-lgs.pages.dev
- 檔案：dist/index.html、dist/manifest.json、dist/assets/（四幕分鏡圖、kitchen.mp4 20秒照片換幕影片、poster）
- 內容：廚房至少100坪、上下兩層；下層料理備料出餐，上層儲藏空間與休息室、可看到樓下狀況；未來不排除高級鐵板燒、先預留；隔間待定先初步規劃（平面示意與動線）；工法 LGS 模組化建築。
- 規格照原文，待確認分開標示，不編造。分享標題只留主題。
- 接手：改 dist/index.html 後以 wrangler pages deploy dist --project-name kitchen-lgs --branch main --commit-dirty=true 更新同一網址（不加 branch 會變 Preview）；同步 kunhai-meeting-2027/kitchen/（影片與圖片二進位未進 GitHub，README 有網站連結）。

- 2027-01-02 V1：四幕分鏡（下層／上層／鐵板燒預留／LGS模組化外觀）、20秒影片、隔間初規平面圖，部署 kitchen-lgs，存入 kunhai-meeting-2027/kitchen/
- 2027-01-02 V2：廚房位置改餐廳內東端服務量體（非獨立建築）；新增位置幕、LGS幕改大棚內組裝、poster同步，影片20秒精選五幕，平面圖加餐廳大棚位置條，規格加位置列。
- 2027-01-02 V3 品質優化（內容不變）：對比 AA（mut 加深至 #4f5a52）、nav 觸控 52px、五圖 lazy+1280×720 寬高、影片 preload=none、scroll-margin 76px、規格表與平面圖手機橫捲（首欄 sticky）、focus-visible、reduced-motion、skip link；手機390/桌機1440截圖驗（shots/）。
