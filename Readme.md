# Common Security
## 需求情境
#### 一、提供專案共用編碼、加/解密元件使用
#### 二、目前支援的編碼或加/解密演算法類型
- 編碼方法
1. Base 64
- 無須加密金鑰(Key)或初始值(IV:Initial Value)
3. MD5 ：無法反解密！
- 須加密金鑰(Key)或初始值(IV:Initial Value)
3. DES：Key、IV使用8個字元；若無IV取Key為IV
4. AES：Key使用32個字元、IV使用16個字元；，若無IV取Key前16碼為IV
#### 三、工具下載
- [加/解密小工具：Common.SecurityTool.zip](https://drive.google.com/file/d/15Fv6m6KY28uJAjSsL5lGx3HDLOWDubbA/view?usp=sharing)
- [供專案參考使用共用元件dll](https://drive.google.com/file/d/1YLlUo-mEwSG8kMQ7bEB1uTtIJaUP4URR/view?usp=sharing)

#### 二、appsettings.json 設定檔
```
{
    "DESSettings": { //加密金鑰KEY(8個字元) ，初始化向量IV(8個字元)
        "KEY": "12345678",
        "IV": "87654321",
        "ExtensionSettings": { //選填：額外的 KEY、IV 組合
            "Ext01": {
                "KEY": "ABCDEFGH",
                "IV": "HGFEDCBA"
            },
            "Ext02": {
                "KEY": "11223344",
                "IV": "44332211"
            }
        }
    },
    "AESSettings": { //加密金鑰KEY(32個字元) ，初始化向量IV(16個字元)
        "KEY": "123456789012345678901234567890AB",
        "IV": "1234567890ABCDEF",
        "ExtensionSettings": { //選填：額外的 KEY、IV 組合
            "Ext01": {
                "KEY": "ABCDEFGHIJKLMNOPQRSTUVWXYZ123456",
                "IV": "ABCDEFGHIJKLMNOP"
            }
        }
    },
    "AppSettings": {
        "Algorithm":  [ "Base64", "MD5", "DES", "AES" ] 
    }
}
```

#####  說明：
- DESSettings 、AESSettings：需要設定 Key、IV，請自行修改
    - ExtensionSettings（選填）：額外的 KEY、IV 組合，名稱（如 Ext01、Ext02）會顯示在演算法右邊的下拉選單，選擇後帶入對應的 KEY、IV；選「請選擇...」回到預設值。沒有設定時，下拉選單不顯示
    - KEY、IV 長度規則與上方相同（DES：8/8 個字元；AES：32/16 個字元）
-  AppSettings：
    - Algorithm ：提供Winform 下拉演算法的種類，目前支援4種類型

#### Release 版本
| 版本 | 日期 | 異動描述 |
|------|------|----------|
| v1.0.0 | 2024-06-11 | 初版：支援 Base64、MD5、DES、AES 編碼及加/解密，提供 Winform 小工具 |
| v1.1.0 | 2026-12-02 | 小工具新增「擴充設定」下拉選單：DESSettings、AESSettings 可加入 `ExtensionSettings`（如 Ext01、Ext02，各自設定 KEY、IV），選擇後帶入對應的 KEY、IV；選「請選擇...」回到預設值；沒有設定 `ExtensionSettings` 時下拉選單隱藏 |
