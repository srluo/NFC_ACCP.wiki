採用 `NFC ReWriter` APP 中的 `Custom Transceive` 編寫TAG的記憶體

> **Go SLEEP NOW** 立即進入休眠狀態：於第0x27頁，寫入`64 44 AA 00`
```
    A2 27 64 44 AA 00
```

> **RESET RTC** 重設RTC的日期與時間：於第0x27頁，寫入`64 44 A0 00`；並於第0x24頁寫入`14 yy mm dd`；第0x25頁寫入 `01 HH MM SS`。
```
    A2 27 64 44 A0 00 ;
    A2 24 14 15 0B 0A ; ex. 2021/NOV/10
    A2 25 01 0C 10 01 ; ex. 24H 12:16:01
```
