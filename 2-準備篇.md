Welcome to the NFC_ACCP wiki!

### 創意啟動之前

使用Arduino IDE來開發與編譯此專案前，請先安裝相關的主板(Board)與會使到的程式庫(Libraries)；

首先，在 Arduino -> Preferences...  裡的 Additional Boards Manager URLs: 加入下面的連結

    https://files.seeedstudio.com/arduino/package_seeeduino_boards_index.json

然後，到 Tools -> Boards: -> Board Manager 尋找 “Seeed SAMD Boards" 並安裝；
接下來，安裝程式庫：
* RTC PCF8563
    https://github.com/Bill2462/PCF8563-Arduino-Library
* SAMD SLEEP Mode
    https://github.com/LowPowerLab/LowPower
* DFRobot DFPlayerMini
    https://github.com/DFRobot/DFRobotDFPlayerMini
* OLED Display U8g2
    https://github.com/olikraus/U8g2_Arduino/archive/master.zip

以上，全部安裝成功後，就可以在 [<> Code](https://github.com/srluo/NFC_ACCP) 下載程式原始碼，解開ZIP檔會得到一個名為 `NFC_ACCP-main` 的目錄，請先將此目錄更名為 `MP3_ACCP_NFCduino_V1H_EQ` ，然後在此目錄下，點選主檔 `MP3_ACCP_NFCduino_V1H_EQ.ino` 即可。

![](https://user-images.githubusercontent.com/17289414/141126640-e4443eec-b2c8-456f-ab1d-756235b6a5ae.png)

上圖可以看到此NFC ACCP的所有程序，而我習慣把一些功能性(Function)的程序，另外以Tab方式獨立出來，一方面可以讓閱讀性提高，不至於讓主程序變得很冗長；也可以清楚知道各功能模組的運作。這些Tabs包括：
* `Display` 顯示本機狀態、目前時間、播放模式與音軌的目錄與曲目編號...等。
* `GenRandom` 產生隨機選擇且不重複的某區間序列。
* `NFC_ReWriter` 啟動ISO14443A通訊協定的設定，並支援對NFC Type II的TAG掃描與其記憶體的讀取及編寫。 
* `QuizGame` 以世界10國的國歌為題的語音問答(Quiz)遊戲程序：答對3題則過關，反之，答錯達3題就失敗。
* `SetPlayer` 設定MP3播放器播放時的音量、等化器(EQ)模式與取得播放器目前的狀態。
* `SetRTC` 設定與調整RTC的日期與時間，並顯示目前的時間。
* `TagPgmer` 可以針對特定的X-DISC，進行曲目資訊(Page 0x24 - 0x27)的複製功能。
