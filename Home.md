Welcome to the NFC_ACCP wiki!
/Users/rogerluo/Desktop/2021-11-10 21.48.26.png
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

以上，全部安裝成功後，就可以在 <>Code 下載程式原始碼，解開ZIP檔會得到一個名為 `NFC_ACCP-main` 的目錄，請先將此目錄更名為 `MP3_ACCP_NFCduino_V1H_EQ` ，然後在此目錄下，點選主檔 `MP3_ACCP_NFCduino_V1H_EQ.ino` 即可。

![](https://user-images.githubusercontent.com/17289414/141126640-e4443eec-b2c8-456f-ab1d-756235b6a5ae.png)
