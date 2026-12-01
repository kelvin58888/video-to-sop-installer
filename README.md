# video-to-sop 安裝包

這裡提供 **video-to-sop** 的公開安裝包下載；原始版本管理專案維持私有。下載不需要 GitHub 帳號。

## 下載

[下載 V1.10.2 安裝包（ZIP）](https://github.com/kelvin58888/video-to-sop-installer/releases/download/v1.10.2/video-to-sop-online-installer-v1.10.2.zip)

SHA-256：`ffa27947fd7b4978f596e57b852db6c6a76c373dfd3a5bc6d19c86cb62bba21f`

## 安裝

1. 將 ZIP **完整解壓縮**。不要直接在壓縮檔內執行安裝程式。
2. Windows：在解壓縮資料夾的檔案總管網址列輸入 `powershell` 並按 Enter，然後執行：

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\Install-Windows.ps1
   ```

3. macOS：雙擊 `Install-macOS.command`。若系統阻擋，按住 Control 點選檔案，再選擇「打開」。
4. 依畫面選擇一種或兩種外語。繁體中文固定為主語言；外語可選越南文、印尼文或泰文。安裝器只補齊所選語言需要的字型。
5. 安裝完成後重新啟動 Codex。安裝結果會寫入 `Documents/Codex/SOP_System/logs/`。

如果 Windows 顯示亂碼、腳本剖析錯誤或安裝報告錯誤，請確認使用的是 **V1.10.2**，且安裝程式來自上方新解壓縮的資料夾。
