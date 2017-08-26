**`()`: アイコン**

**`[]`: ボタン**

***

## monitor (slit jaw)
---

- IDLを立ち上げる
> (SSWidl)をクリック

- 観測プログラムをを立ち上げる

    IDL> .r progui


- preview
> prev: [start] をクリック

これから画像を微調整するときの monitor になるので、まだ preview を stop しなくていい。

- 露出は臨機応変で決める。他のカメラと特に揃えなくてもいい。
> exp: 50,000 usec --> enterを押す

- filename を決める。これはデータの名前の頭になる。
> fnam: pro --> enterを押す　（prominenceの場合）

- １つのファイルに画像何枚を入れる？（常に 1）  
> nimg: 1 --> enterを押す

- file の時間間隔
> dt: 5.0 sec  --> enterを押す

> 注意：以下のパラメータは全部プロミネンスの観測例

## PC4
---

1. IDLを立ち上げる
    
- `(IDL6.2)`をクリック

2. 観測プログラムをを立ち上げる

    IDL> .r xeva640_obs


3. preview

- `[Preview]` をクリック
- 出てきた window の `[START]` をクリック 
- 同じ window 画面上のどこかをクリック。しばらく待つと、カメラの温度は 260K まで下がる
    > 注意: 画像をこれから微調整するので、まだ preview を exit しなくていい。
- できたら、同じ window の `[EXIT]` をクリック

4. 露出。スペクトルを撮るカメラ同士の間に露出を揃える必要はある。

- exp: 200,000 usec 
- キーボード`[enter]`を押す

5. 毎回撮る画像の枚数

- Frames: 100 
- キーボード`[enter]`を押す

6. 同期を確保するための待つ時間（臨機応変）

- Waiting: 12 sec
- キーボード`[enter]`を押す

7. cadence modeまだできてないので、

- `[free on]` をチェック。cadenceは効かなくなる

8. 波長対応関係

- Wavelength: 10830 A
- キーボード`[enter]`を押す

9. 波長板の回転周期（ここはfilenameに残すため）

- Period: 10 sec/rev
- キーボード`[enter]`を押す

10. 波長板の名前

- Wave plate: LUCEO127#2

11. filename を決める。これはデータの名前の頭になる。

- Fname: pro （prominenceの場合）
- キーボード`[enter]`を押す


## PC3
---

1. IDLを立ち上げる

- `(IDL6.4)`をクリック

2. 観測プログラムをを立ち上げる

    IDL> .r hsp_sub

3. preview

- `[Preview start]` をクリック
- 出てきたwindowで画面上のどこかをクリック
    > 注意：画像をこれから微調整するので、まだ preview を exit しなくていい。
    - exitするには、[preview stop]をクリックすればいい

4. 露出。スペクトルを撮るカメラ同士の間に露出を揃える必要はある。

- exp: 200,000 usec 
- キーボード`[enter]`を押す

5. gain

- gain: 0
- キーボード`[enter]`を押す

6. binning。prominence光量足りないので、binxとbinyを`4`にしたほうがいい。光球の場合は`1`

- binx: 4 
- キーボード`[enter]`を押す
- biny: 4  
- キーボード`[enter]`を押す

7. 同期を確保するための待つ時間（臨機応変）

- Waiting: 12 sec
- キーボード`[enter]`を押す

8. cadence modeまだできてないので、

- `[free on]` をチェック。cadenceは効かなくなる

9. 波長対応関係

- Wavelength: 8542 A
- - キーボード`[enter]`を押す

10. 波長板の名前

- Wave plate: LUCEO127#2

11. filename を決める。これはデータの名前の頭になる。

- Fname: pro 　（prominenceの場合）
- キーボード`[enter]`を押す


## PC2
---

1. IDLを立ち上げる

- `(IDL6.4)`をクリック

2. 観測プログラムをを立ち上げる

    IDL> .r hsp_sub

3. preview

- `[Preview start]` をクリック
- 出てきた window で画面上のどこかをクリック
    > 注意：画像をこれから微調整するので、まだ preview を exit しなくていい。
    - exitするには、[preview stop]をクリックすればいい

4. 露出。スペクトルを撮るカメラ同士の間に露出を揃える必要はある。

- exp: 200,000 usec 
- キーボード`[enter]`を押す

5. gain

- gain: 0
- キーボード`[enter]`を押す

6. binning。prominence光量足りないので、binxとbinyを`4`にしたほうがいい。光球の場合は`1`

- binx: 4 
- キーボード`[enter]`を押す
- biny: 4  
- キーボード`[enter]`を押す

7. 同期を確保するための待つ時間（臨機応変）

- Waiting: 12 sec
- キーボード`[enter]`を押す

8. cadence modeまだできてないので、

- `[free on]` をチェック。cadenceは効かなくなる

9. 波長対応関係

- Wavelength: 8662 A
- - キーボード`[enter]`を押す

10. 波長板の名前

- Wave plate: LUCEO127#2

11. filename を決める。これはデータの名前の頭になる。

- Fname: pro 　（prominenceの場合）
- キーボード`[enter]`を押す

## PC1
---

1. IDLを立ち上げる

- (IDL6.4)をクリック

2. 観測プログラムをを立ち上げる

    IDL> .r hsp

3. preview

- `[Preview　start]` をクリック
- 出てきた window で画面上のどこかをクリック
    > 注意：画像をこれから微調整するので、まだ preview を exit しなくていい
    - exitするには、[preview stop]をクリックすればいい

4. 露出。スペクトルを撮るカメラ同士の間に露出を揃える必要はある。

- exp: 200,000 usec
- キーボード`[enter]`を押す

5. gain

- gain: 0  
- キーボード`[enter]`を押す

6. binning。prominence光量足りないので、binxとbinyを`4`にしたほうがいい。光球の場合は`1`

- binx: 4 
- キーボード`[enter]`を押す
- biny: 4
- キーボード`[enter]`を押す

7. 同期を確保するための待つ時間；親だから要らない

8. cadence modeまだできてないので、

- `[free on]` をチェック。cadenceは効かなくなる

9. 波長対応関係

- Wavelength: 5876 A 
- キーボード`[enter]`を押す

10. 波長板の名前

- Wave plate: LUCEO127#2

11. filename を決める。これはデータの名前の頭になる。

- Fname: pro 　（prominenceの場合）
- キーボード`[enter]`を押す

12. 波長板の回転周期を決める

- Period of rotating wave plate: 10 
- キーボード`[enter]`を押す
    - 押すと、回転波長板が回り始める。

---

パソコンのカメラ preview を全部 stop あるいは exit して、[観測開始](https://github.com/Kouui/Hida-Horizontal-Spectro-Polarimeter/wiki/観測開始)に入る。
***

[previous step](https://github.com/Kouui/Hida-Horizontal-Spectro-Polarimeter/wiki/パソコンのセットアップ)  　　　　　　　　 [next step](https://github.com/Kouui/Hida-Horizontal-Spectro-Polarimeter/wiki/観測開始)