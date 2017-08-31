# 目標項目

## 優化Log(日誌)機制

### 內容


依照架構需要所定義的 Log 規格，優化 Log SDK 給 Zeus,TPVerify 使用

定義與轉移Zeus, TPVerify Log存放路徑，以符合新的 ELK (Elasticsearch/LogStash/Kibana) 日誌 (Log) 架構

修改 Log 紀錄機制，符合 Filebeat, ELK 架構

### 衡量標準

1. Log SDK 符合對帳機制的格式，應用於 Zeus, TPVerify 中，協助達成對帳架構目標
2. Zeus, TPVerify 的 Log 存放路徑依規範存放於本地端
3. Zeus/TPVerify 透過 NLog 將符合 Log 格式落地於本地端日誌檔，結合 Filebeat, ELK 架構 可於 Kibana 上查詢 Log
4. Optional: Log SDK 符合分散式追蹤機制的格式，應用於 Zeus, TPVerify 中，達成分散式追蹤架構，可於 Kibana 或 Zipkin 查詢 Zeus，TPVerify 系統效能瓶頸
5. Log file size retention
5. 效益：主動，事先，快速

## 建置開發環境

### 內容

協助各品牌前端與後台容器化開發環境建置

Zeus, TPVerify 開發環境建置

協助建置開發環境各品牌資料庫

### 衡量標準

1. Zeus, TPVerify docker images 建置
2. docker-compose 啟動 Zeus 與 TPVerify docker conatiners 於單機
3. 使用 docker swarm 啟動 Zeus 與 TPVerify docker conatiners 於多機

## 建置 TPVerify 新架構

### 內容

1. 重構 API
2. 協助建置 API 開發過程中需要的架構
3. 目標: 統一 API

### 衡量標準

1. API 相關問題統整與記錄
2. 架構問題與解決方案統整紀錄

## 協助新進人員熟悉工作環境與內容

### 衡量標準

1. 整理與補充SOP
2. 檢核新人是否符合SOP



## 日常維運

### 內容

1. 協助 RD 處理 Gitlab 版控相關問題
2. 蒐集 RD 相關架構問題，從架構與技術上討論與整理可運用於全公司的解決方案

### 衡量標準

1. 版控相關問題統整與記錄
    降低上版、CI錯誤
2. 架構問題與解決方案統整紀錄