***

1. `PC7の起動ボタン`を押す（ラックの右下にある）
2. t1-roomが `ON になってることを確認` （入り口の右側）
3. t1-boxの`スイッチのオレンジのボタンを押す`　（ラックの上、天気モニターの隣にある）
4. PC7に`パスワードを入力し、ログインする`（パスワードは全SMART共通）
5. モーター電源を`スイッチ ON`　（入り口の左側）
6. smartftpのwebbrowser で`ネットワークカメラを確認`
7. PC7で、スタート横一つ目の`アイコン[SMART望遠鏡コントロールソフト]をクリック` --> `[システムPCリンクモード]を選択`
8. PC7で、スタート横二つ目の`アイコン[観測ソフト]をクリック` --> `[観測モード]を選択`

     望遠鏡全体をコントロールする GUI が表示される

9. 原点復帰
  ```
  Equatorial telescope block の[origin]をクリック
  ```
  Solar DEC が変化していく? 待ってる間に 10. を実行する

10. T1とT3 のフォーカス設定
  ```
  T1 block と T3 block の[origin]をクリックして、 0 に到着したら[set]をクリック
  ```

  Equatorial telescope block - status - RAとDECのOriginが両方水色点灯となったら、原点復帰完了。

  **日が昇るまで、太陽導入をやっちゃダメ！**

11. `T1カメラ電源を ON にする`（T4パソコンの隣にある）
12. 下のPCからリモートデスクトップで上のPCに入る
  ```
  - t1-room のデスクトップのアイコン[SMART-T1-BOX]をダブルクリック（パスワードは全SMART共通）

  - リモートの日付と時刻をインターネットサーバーで同期（PC7と見比べて、同じだったら同期しなくていい）

  - リモートのデスクトップで、アイコン[T1観測ソフトSDDI]をダブルクリック（30秒以上かかる）
  ```

  もしこの時点で、太陽まだ昇ってなかったら、T3の 1. & 2. を先に実行してもいい

  t3-1. `T3 カメラ電源 ON にし、PC3 を起動する`（カメラ電源は T4 パソコンの側にある；PC3は常に ON 状態？）
  
  t3-2. 今日の観測データ置き場所を確認：`E:ドライブ と F:ドライブの空き容量が多い方にする`

13. 太陽導入
  ```
  Equatorial telescope block の[pointing]をクリック
  ```
  Solar DECが止まったら、導入完了

14. shabar start: 
  ```
  スタート横三つ目のアイコン[hshabar.bat]をクリック --> [start]をクリック
  ```
  ソフト、時間、sharbar が同時に見えるように、ソフトの位置を調整

15. PC7で T1 の蓋を開ける：`T1 block の[open]をクリック`

  T1-status-openが水色点灯になったらOK 

16. t1-room のリモートの T1観測ソフト で、
  ```
  preview
  ```
  をとってみる。太陽が視野内にあることを確認（ない場合はマニュアルに参考してください）

17. t1-room のリモートの T1観測ソフト で、
  ```
  AutoTracking の[ON]を選択

  Auto Run の[ON]を選択

  exposure が 2 msecになることを確認

  sequence の[start]をクリック
  ```
  15秒 cadence、73波長点で撮っていきましょう！

18. t1-room のローカルで、
  ```
  デスクトップのアイコン[smart_live_sddi.bat]を実行 --> [start]をクリック
  ```
  これで、smart_live 用の fits と event_check 用の jpeg が smartftp に転送される

19. smartftp の idlh で
  ```
  IDL> smart_live
  ```

20. 別の idlh で
  ```
  IDL> live_event_ck
  ```
  をやると、秘密キーが聞かれる。`smartftp 隣の紙に書いてあるパスワードを入力し --> enter を押す`

21. **天気 & シーイングの良い時に（観測中のいつでもいい）** hinode pointing を実行
  ```
  IDL> hinode_pointing
  ```
  SMART LIVE の homepage で確認
  - [http://www.hida.kyoto-u.ac.jp/SMART/SDDI](http://www.hida.kyoto-u.ac.jp/SMART/SDDI)
  - [http://www.hida.kyoto-u.ac.jp/SMART/live](http://www.hida.kyoto-u.ac.jp/SMART/live)

***

これで、T1は観測し始めた。**臨機応変的に T1 & T3 のフォーカスを調整し、画像を綺麗にしましょう！**

次に、[T3 を立ち上げましょう](https://github.com/Kouui/Hida-Observatory/wiki/t3)