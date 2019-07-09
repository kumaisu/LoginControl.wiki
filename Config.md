# LoginControl Config
  
## コンソールのログレベル設定  
　　max    ： 全てのログを表示する  
　　full   ： 重要なログを表示する  
　　normal ： 動作が認識するレベルで表示する(Default)  
　　none   ： 全く表示しない  
  
**Debug: normal**  
  
## クマイス鯖独自の動作設定  
**Kumaisu: false**  
  
## MySQL設定  
**mysql:**  
　**host: localhost**  
　**port: 3306**  
　**database: LoginList**  
　**username: root**  
　**password: password**  
  
## 一般へのリスト表示禁止  
**Ignore-Names:**  
　**- Kumaisu**  
**Ignore-IP:**  
　**- 127.0.0.0**  
  
## Player Ping のBroadcastアナウンスを行う  
**PlayerPingBroadcast: false**  
  
## ネットワークDNSからの名前解決を実施するか  
**CheckIP: false**
  
## 規定カウントを越えた場合にアラーム警告  
ゼロならば動作しない  
**AlarmCount: 5000**  
  
## 初期ログインに関する対応設定  
### 初ログイン時に特定場所へテレポートするか  
**FirstPoint: false**  
### テレポート先座標  
**world: world**  
**x: 0.0**  
**y: 0.0**  
**z: 0.0**  
**yaw: 0.0**  
**pitch: 0.0**  
  
## Operatorの場合、協定的にテレポートするか  
**OpJump: false**  
  
## 初期ログイン者へのプレゼント設定  
**Present:**  
　**- BED,1**  
　**- BREAD,32**  
　**- STONE_AXE,1**  
　**- STONE_PICKAXE,1**  
  
## Login時の案内表示用  
/n で改行が可能、複数行の表示に対応
**ANNOUNCE:**  
　**Enabled: true**  
　**Message: "メッセージ"**  
  
## Login/Logout時のコメント表示用  
/n で改行が可能、複数行の表示に対応
国別にメッセージを変更可能  
  
### 新規ログインのメッセージ
**New_Join_Message:**  
　**Enabled: true**  
　**Message: "%$d%player% さん、スナック・クマイスサーバーへ、ようこそ"**  
  
### 二度め以降のメッセージ
**Returning_Join_Message:**  
　**Enabled: true**  
　**Message: "%$b%player% %$dさん、おかえりなさい！ゆっくりしていってね！"**  
  
### ログアウト時メッセージ  
**Quit_Message:**  
　**Enabled: true**  
　**Message: "%$b%player% %$dさんがログアウトしました"**  
  
### キック時のメッセージ
**Kick_Message:**  
　**Enabled: true**  
　**Message: "%$e%player% %$eさんを%$4[%Reason%]%$eにより、サーバーからキックしました"**  
  
## 死亡時のメッセージ類  
注意：完全な実装ができていないので記載省略
  
# 内部エラーのコンソールログメッセージ  
**Message:**  
　**LogFull: "%$aDisplay all logs"**  
　**Reload: "%$aLoginList Config Reloaded."**  
　**ArgsErr: "%$4Invalid argument specification, unknown argument specified"**  
　**OptError: "%$4Incorrect log display specification"**  
  
## 既知のIPアドレスを事前登録し、反応速度をあげる
**110.132.242.177: Snack.Kumaisu.Server**  
  
## CIDR Host List
未実装に付き省略  
