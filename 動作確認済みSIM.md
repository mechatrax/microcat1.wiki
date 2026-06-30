# 動作確認済み SIM

2026年6月30日時点で動作確認済みのデータ通信専用 SIM です。

| キャリア/MVNO     | 備考                                                                                                                                |
| :---------------- | :---------------------------------------------------------------------------------------------------------------------------------- |
| SORACOM           | [SORACOM Air](https://soracom.jp/services/air/)                                                                                        |
| ソフトバンク      | M2M 定額データ通信プラン 4G ※[同社 IoT 認証を取得しているモジュール](https://www.softbank.jp/business/service/iot/module/)のみ利用可能  |
| イプシム          | [固定IPアドレスMVNO イプシム](https://ipsim.net/)                                                                                      |
| NTTドコモビジネス | [IoT Connect Mobile(R) Type S](https://www.ntt.com/business/sdpf.html)                                                                 |
| 1NCE              | [IoT フラットレート](https://1nce.com/)                                                                                                |

# 接続設定

ファームウェアに含まれる MicroPython の `microcat1` ライブラリで LTE に接続します。  
`connect()` の `apn` / `user` / `key`（パスワード）には、使用する SIM の設定を入れてください。

```python
import microcat1

m = microcat1.modem()
m.active(True)
m.connect(apn='「APN」', user='「ユーザー名」', key='「パスワード」')
```

「ユーザー名」「パスワード」が不要な SIM の場合は、その引数を省略してください。

例. SORACOM Air を利用する場合

```python
import microcat1

m = microcat1.modem()
m.active(True)
m.connect(apn='soracom.io', user='sora', key='sora')
```

PPP の認証方式は、通常は指定しなくても自動で対応します（CHAP / PAP）。  
特定の認証方式に固定したい場合は `security` を指定してください。

- `security=microcat1.SEC_CHAP` … CHAP のみ
- `security=microcat1.SEC_PAP` … PAP のみ
- `security=microcat1.SEC_NONE` … 認証なし

```python
m.connect(apn='soracom.io', user='sora', key='sora', security=microcat1.SEC_CHAP)
```

接続できたら `m.ifconfig()` で割り当てられた IP アドレスを確認できます。  
`microcat1` ライブラリの詳細は [ソフトウェア](ソフトウェア#2-ライブラリ) を参照してください。
