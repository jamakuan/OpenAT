# trading_system 經驗索引

參考本機 trading_system 的 f0aa37979a5ae2cf893ab93b75047b760d980149。依據 docs/architecture/SYSTEM-MAP.md、EVOLUTION.md 和接手守則整理。下表記錄需重新驗證的情境，未判定歷史事故根因，也未移植舊程式。

| 舊案線索 | 新案要保留的判斷 | 驗收 |
|---|---|---|
| market_availability.py、test_market_availability.py | 各商品獨立判斷行情是否足以開倉。斷流後只有備援標記價仍不可開倉。 | M07 |
| paper_ab/、test_paper_ab_eligibility.py | 回放只能使用當時可見的資料與商品規格。歷史和合成結果必須可區分。 | M04–M06 |
| EVOLUTION.md 的 #121、#145，以及 storage.py | 成交只入帳一次。讀取用快照不能充當交易帳本。 | M08 |
| EVOLUTION.md 的 #183、test_checkpoint_async_commit.py | 分開驗證正常關機與程序意外終止。檢查點落後時須能重播並去重。 | M08 |
| test_restore_rejection_matrix.py、test_warm_restore.py | 還原時如無法核對狀態，阻止新增曝險並揭露原因。 | M08 |
| strategy_slot.py、risk_policy.py、matching_engine.py | 將策略提出意圖、風控限制、模擬成交與部位保護分開驗收。 | M06、M07、M09 |

舊案 #156 的斷流原因在參考索引仍標示缺乏證據。後續調查保留時間、商品、行情類型、來源事件識別碼及重連紀錄，避免推定單一原因。
