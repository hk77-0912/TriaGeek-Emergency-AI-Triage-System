# TiaGeek Emergency-AI-Triage-System
## 作品介紹 (Project Overview)
TriaGeek 是一套專為急診室設計的智慧化決策支援系統（CDSS）。 我們針對急診室擁塞與檢傷分類（Triage）人力不足的痛點，結合 HL7 FHIR R4 國際醫療標準 與 AI 推理引擎，讓病患在候診或送醫途中即可先行完成「結構化自評」。系統能自動預判 ESI 急救分級，協助醫護人員在最短時間內精準掌握病患狀況，守護黃金救治時間。
## 核心功能 (Key Features)
* AI 預分檢 (AI-Powered Triage)：基於 ESI 第四版標準，自動分析主訴與疼痛分數進行分級預判。
* FHIR 標準對接：資料 100% 以標準格式存儲於 FHIR Server，具備跨院資料交換潛力。
* 醫護儀表板 (Clinician Dashboard)：即時同步病患資訊，支援醫師「覆寫機制」以確保臨床安全。
* RWD 響應式設計：病患端支援手機操作，醫護端適合平板與電腦閱覽。
## 使用到的環境與資料 (Tech Stack & Data)
開發語言：JavaScript (ES6+), HTML5, CSS3  
UI 框架：Tailwind CSS  
醫療標準：HL7 FHIR R4  
後端 API：HAPI FHIR 公開測試伺服器 (https://hapi.fhir.org/baseR4)  
FHIR Resources 使用清單：  
Patient: 管理病患基本識別資料。
Condition: 儲存主訴、發病時間與 AI 預判 ESI 分級。  
AllergyIntolerance: 紀錄病患過敏病史。  
MedicationStatement: 紀錄現有的用藥情況。  
Organization: 定義資料歸屬之醫療機構 (ID: 53652269)。  

## 操作方式 (How to Use)
**1. 病患端 (Patient Intake)**
開啟index.html  
1.進入系統首頁，點選「病患填寫」。  
2.依序輸入個人資訊、主訴症狀、疼痛評分及過敏/用藥史。  
3.確認後點選「送出」，資料將自動轉換為 FHIR 格式上傳至伺服器。  
4.收到AI分級以及初步推斷  
**2. 醫護端 (Doctor Dashboard)**
開啟doctor.html  
1.進入醫師管理介面。  
2.點按「刷新」按鍵  
3.系統會自動執行 API 抓取（Fetching），顯示最新上傳的病患清單。  
4.閱覽 AI 標記的顏色分級（紅色 ESI 1-2，黃/綠為輕症）。  
5.醫師可點擊「覆寫」按鈕，修正並回傳最終判診結果。  

## 👥 團隊成員
CTO(技術長):洪愷娸  
CMO(行銷設計長):蘇枘絜  
CFO(財務長):陳奕寧  
CEO(執行長):吳家儀  
CLO/PM(法務長/產品經理):于子媞  
