**`()`: アイコン**

**`[]`: ボタン**

***

## monitor (slit jaw)
***

- IDLを立ち上げる
> (SSWidl)をクリック

- 観測プログラムをを立ち上げる
```
IDL> .r progui
```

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

## P3
***

- IDLを立ち上げる
> (IDL6.2)をクリック

- 観測プログラムをを立ち上げる
```
IDL> .r xeva640_obs
```

- preview

> [Preview] をクリック --> 出てきたwindowの [START] をクリック  --> 同じwindowで `どこか` をクリック

　　しばらく待つと、カメラの温度は 260K まで下がる。画像をこれから微調整するので、まだ preview を exit しなくていい。できたら、同じwindowの [EXIT] をクリック

- 露出。スペクトルを撮るカメラ同士の間に露出を揃える必要はある。
> exp: 200,000 usec --> enterを押す

- 毎回撮る画像の枚数
> Frames: 100  --> enterを押す

- 同期を確保するための待つ時間（臨機応変）
> Waiting: 2 sec  --> enterを押す

- cadence modeまだできてないので、
> free on をチェック。なので、cadenceは効かなくなる

- 波長対応関係
> Wavelength: 10830 A  --> enterを押す

- 波長板の回転周期（ここはfilenameに残すだけ）
> Period: 10 sec/rev  --> enterを押す

- 波長板の名前
> Wave plate: LUCEO127#2

- filename を決める。これはデータの名前の頭になる。
> Fname: pro --> enterを押す　（prominenceの場合）


## P2
***

- IDLを立ち上げる
> (IDL6.4)をクリック

- 観測プログラムをを立ち上げる
```
IDL> .r hsp_sub
```

- preview
> [Preview start] をクリック --> 出てきたwindowで `どこか` をクリック

    exitするには、[preview stop]をクリックすればいい。画像をこれから微調整するので、まだ preview を exit しなくていい。

- 露出。スペクトルを撮るカメラ同士の間に露出を揃える必要はある。
> exp: 200,000 usec --> enterを押す

- gain
> gain: 0  --> enterを押す

- binning。prominence光量足りないので、binxとbinyを`4`にしたほうがいい。光球の場合は`1`
> binx: 4  --> enterを押す; biny: 4  --> enterを押す

- 同期を確保するための待つ時間（臨機応変）
> Waiting: 1 sec  --> enterを押す

- cadence modeまだできてないので、
> free on をチェック。なので、cadenceは効かなくなる

- 波長対応関係
> Wavelength: 8542 A  --> enterを押す

- 波長板の名前
> Wave plate: LUCEO127#2

- filename を決める。これはデータの名前の頭になる。
> Fname: pro --> enterを押す　（prominenceの場合）


## P1
***

- IDLを立ち上げる
> (IDL6.4)をクリック

- 観測プログラムをを立ち上げる
```
IDL> .r hsp
```

- preview
> [Preview　start] をクリック --> 出てきたwindowで `どこか` をクリック

    exitするには、[preview stop]をクリックすればいい。画像をこれから微調整するので、まだ preview を exit しなくていい。

- 露出。スペクトルを撮るカメラ同士の間に露出を揃える必要はある。
> exp: 200,000 usec --> enterを押す

- gain
> gain: 0  --> enterを押す

- binning。prominence光量足りないので、binxとbinyを`4`にしたほうがいい。光球の場合は`1`
> binx: 4  --> enterを押す; biny: 4  --> enterを押す

- 同期を確保するための待つ時間；親だから要らない

- cadence modeまだできてないので、
> free on をチェック。なので、cadenceは効かなくなる

- 波長対応関係
> Wavelength: 5876 A  --> enterを押す

- 波長板の名前
> Wave plate: LUCEO127#2

- filename を決める。これはデータの名前の頭になる。
> Fname: pro --> enterを押す　（prominenceの場合）

- 波長板の回転周期を決める
> Period of rotating wave plate: 10  --> enterを押す

　　押すと、回転波長板が回り始める。
***

パソコンのカメラ preview を全部 stop あるいは exit して、[観測開始](https://github.com/Kouui/Hida-Horizontal-Spectro-Polarimeter/wiki/観測開始)に入る。
***

[previous step](https://github.com/Kouui/Hida-Horizontal-Spectro-Polarimeter/wiki/パソコンのセットアップ)  　　　　　　　　 [next step](https://github.com/Kouui/Hida-Horizontal-Spectro-Polarimeter/wiki/観測開始)