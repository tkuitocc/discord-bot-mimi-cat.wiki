# 咪咪喵 Discord Bot
<img align="left" width="150" src="https://user-images.githubusercontent.com/35146998/216262913-b40e3070-9fd8-45be-bcf4-bb2ac28a299d.png">
<br>

此機器人是輔助淡江AI創智社社務用，實現社團e化解決方案。<br>
作為類似公司EIP (Enterprise Information Portal)，這個機器人整合了以下**電子簽核**、**請假**、**公告等功能**。
<br>

[🔗 為什麼叫「咪咪喵」？](https://github.com/tkuaiic/tkuaiic-discord-bot-python/wiki/%E7%82%BA%E4%BB%80%E9%BA%BC%E5%8F%AB%E5%92%AA%E5%92%AA%E5%96%B5%EF%BC%9F)
<br><br><br>

## Features
### 1. 權限控管 `/verify`
- 描述：自助領取Discord身份組
- 推出版本：[v0.1.0](https://github.com/tkuaiic/tkuaiic-discord-bot-python/releases/tag/v.0.1.0)
- 實作方式：透過modal表單要求使用者輸入學號及手機作為驗證資料，經資料庫（目前是用Firestore）驗證後使得發身份組給該使用者。
### 2. 幹部專用 `/eip`
- 描述：整合管理社務及幹部之功能
- 推出版本：v0.2.0
    ### 2-1. 請假 `/eip leave`
    - 【描述】幹部請假專用
    - 【推出版本】v0.2.0
    - 【實作方式】透過下拉選單選擇請假活動種類（例會或專案），跳出modal表單讓幹部填寫請假日期、假別及原因
    ### 2-2. 公告 `/eip announcement`
    - 【描述】供幹部發公告用
    - 【推出版本】v0.2.0
    - 【實作方式】透過下拉選單選擇公告活動種類（例會通知單或一般公告），跳出modal表單讓幹部填寫公告標題、日期、內容。