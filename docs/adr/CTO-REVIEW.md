# OpenAT 量化交易架構審查

**建議先做一條能逐筆核對的交易流程，再擴大研究規模。** 第一個交付物應該讓人逐筆看出兩地為何做出不同決定、每筆錢去了哪裡，以及程序中斷後哪些動作可以重做。Discord 補問可以同時開發。

本次從量化交易公司 CTO 的角度，審查 [d66412b 的 30 項決策](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md)。範圍是 [PRD 的雙市場紙上交易](../PRD.md#首版要交付的體驗)，並指出未來投資應等到哪些證據出現。這是送審意見，原 [ADR](README.md) 與 [M01–M12](../acceptance/MVP.md) 仍是現行基準。文中的案例是設計推演，尚無執行結果。

## 先決定什麼

| 決策時點 | CTO 建議 | 代價與改變建議的條件 |
|---|---|---|
| M0 定義比較目標 | 兩地各有固定、不互借的模擬額度。以相同規則及可比較的起始條件觀察市場差異。 | 閒置額度不能挪用。若要研究資金如何在兩地分配，另做組合實驗，記錄爭用額度時的裁決順序。 |
| M0 定義回放、M2 驗收報告 | 以策略實際能取得資訊的時間決策，標明歷史近似值。報告分列試驗次數、挑選過程與未參與挑選的評估結果。 | 只有小時線時能回答的問題較少。若有逐筆與接收時間紀錄，再提高撮合精度。 |
| M3 驗收重啟復原 | 先用單一寫入者處理同一帳本，讓一次決策的結果可以找回。重播原始行情，對照不中斷時的逐筆紀錄。 | 序列處理會限制吞吐量。若量測證明跟不上行情，再按互不共用額度的帳本切分。 |

**最有力的反方意見**是先交付完整 Discord 流程，才能及早知道使用者能否把策略說清楚。建議保留 [M1 的補問與拒絕流程](../ROADMAP.md)，並讓同一份 StrategySpec 在離線範例跑完一輪。若使用者更改「突破」的定義，應看得出第一個變動的訊號及其帳務影響。這項對照只需小型固定行情，無須先收齊一年資料或等五個頁面完成。

## 逐項裁決

保留 8 項、修訂 17 項、延後 5 項。「保留」表示原方向符合首版成本與需求，「修訂」表示還需補上會改變結果的規則，「延後」表示先不承諾該項擴充，首版已列出的限制仍有效。最後一欄列出可支持或推翻建議的證據。案例連結指向[補充驗收提案](../acceptance/CTO-SCENARIOS.md)。

### 01–10　策略、資金與平台邊界

| ADR | 建議 | 原決策面對的反例 | 建議採用的判準 |
|---|---|---|---|
| [01](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L7) DSL 與 Python SDK | 保留 | 受限 DSL 能拒絕無法表達的規則。「突破」若被翻成持續高於均線，仍會生成合法但錯誤的程式。 | 用相等、高於、持續高於三根有效資料核對，只在首次跨越觸發。未支援的規則停在草稿。累積具體缺例後再談 SDK。 |
| [02](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L8) AI 自主交易團隊 | 延後 | 同一 Agent 若能提出、反覆挑選及核准策略，就能不斷重試到結果好看。 | 保留人工觸發。先證明候選策略不能自行修改評估標準、增加預算或取得啟動權，才擴大自治。 |
| [03](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L9) 跨資產與雙交易所 | 修訂 | 同一個數量值在兩地可能代表不同名目曝險。只比對策略雜湊會漏掉合約規格。 | 策略規則與逐市場商品設定分開識別。按當時的合約乘數、數量單位與級距還原曝險，揭露取整差額。見 [案例 A](../acceptance/CTO-SCENARIOS.md#a)。 |
| [04](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L10) 多市場事件驅動 | 修訂 | 依交易所時間重新排序，可能讓晚到的收盤確認提前參與決策。跨市場等齊事件又可能讓健康市場一起停擺。 | 每市場記錄可見時間及同時事件順序。延遲單邊收盤確認，另一邊在全域限制可核對時照常決策。見 [案例 B](../acceptance/CTO-SCENARIOS.md#b)。 |
| [05](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L11) 資金層級與策略帳本 | 修訂 | 帳本獨立仍可同時花掉同一份剩餘額度。單靠鎖也可能讓處理先後決定績效。 | 先保留各市場額度，再核准意圖。互換處理順序，獨立比較的結果一致，部分成交與撤單後無重複占用。見 [案例 A](../acceptance/CTO-SCENARIOS.md#a)。 |
| [06](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L12) 混合執行 | 延後 | 首版獨立執行有利於逐筆歸因。若提早合併互抵意圖，未成交策略也可能被分到費用或損益。 | 維持獨立模擬。等到能說明部分成交、費用、剩餘數量如何分攤，且各策略加總等於總帳，再引入淨額執行。 |
| [07](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L13) 人定上限、AI 研究 | 修訂 | 使用者確認了交易規則，未必同意啟動。研究期間換版或撤回授權，舊紀錄仍可能被工作程序沿用。 | 分別保存規則確認、可搜尋範圍與啟動許可。逐市場啟動時重新核對身分、版本和有效額度。見 [案例 E](../acceptance/CTO-SCENARIOS.md#e)。 |
| [08](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L14) AI 與風控分離 | 保留 | 交易不依賴模型推論是必要邊界。若保護操作仍需 Agent 回覆或研究服務寫入，同樣會中斷。 | 在持倉中關閉推論服務，確認既有規則持續處理行情，風控可拒絕開倉，保護決定有持久紀錄。見 [案例 G](../acceptance/CTO-SCENARIOS.md#g)。 |
| [09](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L15) 平台與 OpenAB | 修訂 | MCP 逾時可以發生在 Core API 已提交之後。若把重新連線視為新指令，同一市場會重複啟動。 | 請求重送、沿用實驗與啟動實例分用不同識別。相同請求鍵搭配不同內容要揭露衝突。見 [案例 E](../acceptance/CTO-SCENARIOS.md#e)。 |
| [10](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L16) 全新重寫 | 修訂 | 重寫能切斷舊依賴，也可能丟掉最昂貴的故障經驗。沿用舊結果又可能保留舊錯。 | 從[舊案索引](../lessons-learned/README.md)挑斷流、損毀檢查點及重複成交。用新規格獨立推導預期結果，為差異留下理由。 |

### 11–20　研究、風控與交付

| ADR | 建議 | 原決策面對的反例 | 建議採用的判準 |
|---|---|---|---|
| [11](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L17) 模組化單體、多程序 | 保留 | 同一套領域規則有助回測與紙上交易一致。分程序仍會共用磁碟、資料庫連線和 CPU。 | 先固定帳本的寫入責任與研究配額。只有在研究限流後仍能重現交易延遲超標，才拆服務。見 [案例 G](../acceptance/CTO-SCENARIOS.md#g)。 |
| [12](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L18) Python 與 Rust | 保留 | 現在先定跨語言介面，可能把仍在變動的數量精度、事件順序固化。 | 先保留語言無關的輸入與預期結果。量測證實熱點在運算，且候選實作逐事件一致，再承擔雙語言維護成本。 |
| [13](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L19) 永續合約優先 | 修訂 | 只有成交帳本時，跨結算持倉的權益可能錯誤。若只按成交價估值，也可能低估持倉期間的回撤。 | 明訂資金費、估值來源、保證金與清算模型涵蓋範圍。未模擬的項目要揭露，資料缺漏不得直接當零。見 [案例 C](../acceptance/CTO-SCENARIOS.md#c)。 |
| [14](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L20) 多階段回測 | 修訂 | 同一年資料反覆用來挑參數與評分，精確重播仍可重現挑選偏差。初篩淘汰的候選也會影響結論。 | 第一版就記錄實際嘗試的參數組數、篩選規則與資料用途。沒有獨立評估資料時只報探索結果。見 [案例 D](../acceptance/CTO-SCENARIOS.md#d)。 |
| [15](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L21) 分層市場資料 | 修訂 | 快照雜湊只能辨識檔案。事後更正的商品規格若回填歷史，可能讓當時無法成交的數量變成合法。 | 保存規格的生效時間、可知時間及來源。遇到同時生效的矛盾紀錄，調換輸入順序仍要拒絕或依預先聲明的來源優先序裁決。 |
| [16](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L22) 沙箱與交易意圖 | 修訂 | 即使只有 DSL，兩個各自合法的減倉意圖也可能合計超過持倉，讓保護操作反向開倉。 | 執行端依同方向持倉與待成交減倉量核算。持有 1、已有 0.7 待平時，再要求平 0.7，最多再接受 0.3，且成交時重新檢查。 |
| [17](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L23) 授權與漸進調額 | 修訂 | 同一策略名稱下改變部位規則、槓桿或執行模式，可能繼承不相符的舊許可。 | 列出必須重新核准的變更。紙上額度不能轉成實盤能力，任何入口要求實盤都拒絕並記錄。見 [案例 E](../acceptance/CTO-SCENARIOS.md#e)。 |
| [18](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L24) 端到端 MVP | 保留 | 完整操作能暴露跨系統問題，但一次漂亮的示範可能只涵蓋成功路徑。 | 保留一條完整流程，再讓其中一地資料不足。任務應保留另一地結果、標出部分完成，且不產生雙市場排名。 |
| [19](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L25) 五頁工作台 | 修訂 | 五個頁面都能開啟，仍可能顯示不同時間的部位或沿用過期啟動狀態。 | 各頁顯示資料截至時間與任務、版本、實例關聯。刻意讓投影落後，畫面顯示過期，控制指令仍以核心最新狀態裁決。 |
| [20](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L26) 策略版本登錄 | 修訂 | Git、資料庫與產物分開更新時，任一寫入失敗都可能留下找不到內容的已發布版本。 | 先核對不可變產物與來源，再提交可執行狀態。缺檔、雜湊不符及發布中斷均禁止新啟動。保留舊版執行所需的產物。 |

### 21–30　復原、部署與自主研究

| ADR | 建議 | 原決策面對的反例 | 建議採用的判準 |
|---|---|---|---|
| [21](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L27) 藍綠策略切換 | 修訂 | 停止新開倉仍可能收到撤單途中的成交。只看部位歸零，可能讓兩版同時接管。 | 舊版負責晚到成交。待部位、掛單與在途事件全部核清再交接。等待可取消，逾時不自行強平。見 [案例 F](../acceptance/CTO-SCENARIOS.md#f)。 |
| [22](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L28) 事件、快照與對帳 | 修訂 | 每個成交鍵只入帳一次，重播同一行情仍可能生成第二張委託。無成交時也可能重扣資金費。 | 保存來源事件到決策與委託的穩定對應。重播原始輸入與結算事件，對照未中斷帳本。見 [案例 C](../acceptance/CTO-SCENARIOS.md#c)。 |
| [23](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L29) 雙 VM 與仲裁 | 延後 | 選出新主機仍可能有舊任期已送出的委託。接管速度無法說明何時能安全恢復開倉。 | 沿用[任期檢查](../ARCHITECTURE.md#執行還原與接管)。在網路分割、閘道故障與舊主復歸下，分開量測偵測、隔離、對帳和恢復時間，確認在途結果未知時不重送。 |
| [24](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L30) 混合部署 | 延後 | 兩套部署平台會增加升級和復原路徑。單機眼前更容易忽略資料庫與行情快照的備份時間差。 | 首版保留 Compose。先從備份重建一筆指定實驗，核對快照清單和帳本。若實測復原時間或資料損失超過容忍上限，再評估分開部署。 |
| [25](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L31) 獨立儲存庫 | 保留 | 獨立發版有價值，但引用了另一個專案的本機路徑，新成員可能無法重建判斷。 | 首例的輸入、期望與來源版本可在 OpenAT 單獨取得。舊庫用於追溯，不成為啟動或驗收相依。 |
| [26](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L32) OpenAT 名稱與定位 | 保留 | 名稱中的 Autonomous 容易讓使用者把自動產生策略理解為已獲交易授權。 | 沿用名稱。在首次回覆與報告清楚區分草稿、回測、紙上交易及實盤不可用。僅改名無法解決授權歧義。 |
| [27](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L33) 多租戶預留 | 保留 | 首版只有一個工作區，仍可能把 Agent 身分和核准人的身分混用，尤其是背景續跑及讀取快取。 | 保留工作區、發起人、代理者與核准紀錄。從 Web、MCP、背景任務重查相同結果，越權者均不能取得資料或重用結果。 |
| [28](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L34) 多 Agent 競爭 | 延後 | 比較一個試過 1,000 組的 Agent 與只試 10 組的 Agent，容易把搜尋預算當成研究能力。 | 先固定共同資料、成本、可見範圍、評分規則與資源上限，再揭露各自嘗試數和共享資訊。見 [案例 D](../acceptance/CTO-SCENARIOS.md#d)。 |
| [29](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L35) 階層研究預算 | 修訂 | 剩一次額度，兩個 Worker 同時領取可能各跑一次。程序中斷後也可能一直占著預留額度。 | 以工作識別碼原子預留、結算與回收。重領前確認舊執行者失去提交資格，已花成本不得因重試消失。見 [案例 G](../acceptance/CTO-SCENARIOS.md#g)。 |
| [30](https://github.com/jamakuan/OpenAT/blob/d66412b1abe307b4b309a40c89202e577663c5a8/docs/adr/README.md#L36) 研究記憶與自主循環 | 修訂 | [重用清單](../ARCHITECTURE.md#研究記憶與續跑)未明列成交模型和評估區間。重用舊結果可能掩蓋模型差異，也可能把同一證據計為多次成功。 | 從完整實驗輸入產生重用依據。沿用結果連回來源，刻意重跑保留新編號，兩者均不增加獨立樣本數。見 [案例 D](../acceptance/CTO-SCENARIOS.md#d)。 |

## 交付順序與覆核範圍

1. **M0–M1**　用手算範例固定額度、事件時間與入帳結果。同步保留 Discord 對缺少授權和無法表達規則的追問。
2. **M2**　讓同一小段行情經兩地規格換算，保存可重播的實驗輸入。未說明試驗範圍前，報告只描述跑出的結果。
3. **M3–M4**　先演練部分成交、當機、撤權和晚到成交，再用 Web 與 Discord 核對同一筆紀錄。單機演練不能證明雙機接管或實盤資格。

本次審查將「能否比較兩地」「能否在當時成交」「重播會不會多做一次」列為對應里程碑的阻擋項。其餘意見可跟著開發收斂。這三項的解除條件分別見案例 A、B、C。若現有設計已用其他方式滿足條件，提交可重現紀錄即可，不限定資料表或訊息傳遞技術。

本輪為單一審查者依文件所作的判斷。目前能確認的是規格與驗收案例涵蓋哪些情境。實際延遲、負載上限及故障機率尚無量測。由 Jama 決定採納範圍，未另設日期。
