此處範例皆採用 `NFC ReWriter` APP 中的 `Custom Transceive` 編寫TAG的記憶體

> **ALBUM PLAY** 專輯播放模式，可接續並循環播放專輯目錄內所有曲目。

| 頁址 | 目錄編號 | 目前曲目號 | 曲目總數 | 播放模式 |
| :---: | :---: | :---: | :---: | :---: |
| `Addr.` | Folder | CurrTrack | TrackCount | EQ \| MODE |
| `0x27` | 0x02 - 0x63 | 0x01 - 0xFF | 0x01 - 0xFF | 0xX**0** |

X：`高4位元`表啟用EQ模式：0:Normal/1:Pop/2:Rock/3:Jazz/4:Classical/5:Bass；
```
A2 27 63 01 12 10 ; 此例為：以ALBUM PLAY模式，播放目錄0x63(99)內，所有共18首曲目；並設定等化器(EQ)為Pop模式。
```

***

> **A-B REPEAT / SINGLE** 區間循環播放，指定播放目錄內從A首到B首間所有曲目。或單首曲目播放，指定播放目錄內單一首曲目。

| 頁址 | 目錄編號 | 起始曲目號 | 曲目總數 | 播放模式 |
| :---: | :---: | :---: | :---: | :---: |
| `Addr.` | Folder | Start Track | TrackCount | EQ \| MODE |
| `0x27` | 0x02 - 0x63 | 0x01 - 0xFF | 0x01 - 0xFF | 0xX**1** |

X：`高4位元`表啟用EQ模式：0:Normal/1:Pop/2:Rock/3:Jazz/4:Classical/5:Bass；
```
A2 27 61 05 09 01 ; 此例為：以A-B REPEAT模式，播放目錄0x61(97)內，自第005曲開始至後9首曲子；並設定EQ為Normal模式。
```

***

> **AUDIO GUIDE** 語音導覽模式，可切換多國語言來播放相對應語音說明。

| 頁址 | 目錄編號 | 起始曲目號 | 曲目總數 | 播放模式 |
| :---: | :---: | :---: | :---: | :---: |
| `Addr.` | Folder | Track | Count | MODE |
| `0x27` | 0x02 - 0x63 | 0x01 - 0x63 | **0x01** | **0x02** |

```
A2 27 5B 04 01 02 ; 此例為：以AUDIO GUIDE模式，播放目錄0x5B(91)內，第004首語音檔；
                    如國別切換至EN時，ACCP會自動播放第104首語音檔；
                    如國別切換至JP時，ACCP會自動播放第204首語音檔；以此類推...
```

***

> **BGM PLAYER** 背景音樂隨選播放，在指定專輯目錄內以隨機方式播放。

| 頁址 | 目錄編號 | 目前曲目號 | 曲目總數 | 播放模式 |
| :---: | :---: | :---: | :---: | :---: |
| `Addr.` | Folder | Track | TrackCount | EQ \| MODE |
| `0x27` | 0x02 - 0x63 | **0x01** | 0x01 - 0xFF | 0xX**3** |

X：`高4位元`表啟用EQ模式：0:Normal/1:Pop/2:Rock/3:Jazz/4:Classical/5:Bass；
```
A2 27 62 01 14 43 ; 此例為：以BGM PLAYER模式，隨選播放目錄0x62(98)內，所有共0x14(20)首曲子；並設定等化器(EQ)為Classical模式。
```

***
