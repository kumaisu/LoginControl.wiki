## ログインの履歴参照  
**/Loginlist [d:yymmdd] [u:player name] [full]**  
  
d:指定日付を参照  
u:プレイヤーの過去履歴を参照  
full 重複履歴も表示する  
  
**/LoginCtl info IPAddress**  
IPアドレスの情報を表示  
  
**/LoginCtl chg IPAddress HostName**  
IPアドレスの情報変更  
  
**/LoginCtl add IPAddress HostName**  
新規IPアドレス情報を追加  
  
**/LoginCtl del IPAddress**  
IPアドレス情報を削除  
  
**/LoginCtl PingTop [MaxCount]**  
参照回数のトップリストを表示  
MaxCount 表示する行数  
  
**/LoginCtl count IPAddress ( num or Reset )**  
IPアドレスの参照回数の変更  
num 任意の参照回数  
Reset ゼロに設定  
  
**/LoginCtl search word**  
ワード検索に該当するIPアドレス情報の表示  

**/LoginCtl checkIP**  
IPアドレスのDNS情報を照会  
  
**/LoginCtl reload**  
config.yml をリロードする  

**/LoginCtl status**  
コンフィグ設定を確認する  

**/LoginCtl Console [max/full/normal/none]**  
コンソールへのログレベルを変更する  
　　max ： 全てのログを表示する  
　　full ： 重要なログを表示する  
　　normal ： 動作が認識するレベルで表示する(Default)  
　　none ： 全く表示しない  
