### ◇Config/EffekseerPlayerPlugin.ini

iniファイルの項目を以下に示す。  
**すべて[Config]セクション** とする。

| キー                 |型      |デフォルト   | 対応版 |説明            
|:---------------------|:-----:|:---------:|:---:|:----------------
|ToggleWindow          |KeyCode| F12       | - |メニュー表示キー
|ToggleWindowModifier  |string | -         | - | メニュー表示キーの修飾キー(alt, control, shiftを指定可能)<br> (カンマ区切りで複数指定可)<br> 指定キーのいずれか一つで判定
|efkDir                |string | --        | - | efkディレクトリ<br>指定パスが存在しない場合はUnityInjector\Config\efkを使用
|SliderMaxLocation     | float |  2        | - | 位置をするスライダーの最大値
|SliderMaxScale        | float |  10       | - | スケールを指定するスライダーの最大値
|SliderMaxSpeed        | float |  10       | 0.1.0 | 再生速度を指定するスライダーの最大値
|SSWithoutUI 　　　　　　　　| bool  |  false    | 0.1.0 | スクリーンショット撮影時にUIを消すか
|WindowSizeRate        | float |   0       | - | 解像度のレート:1で等倍. 0以下で解像度に合わせて自動算出(まだ微妙)
|effectInstances       | int  | 1600       | - | エフェクトインスタンスの最大数
|maxSquares            | int  | 8192       | - | 描画できる四角形の最大数
|soundInstances        | int  |   16       | - | サウンドインスタンスの最大数
|isRightHandledCoordinateSystem| bool | false | - | エフェクトの座標系(trueなら1.3以前と同じように読み込まれる)
|enableDistortion       | bool |  true      | - | 歪みエフェクトを有効にする(falseにすると描画処理が軽くなる)
|suppressMultiplePlaySound | bool | false   | 0.1.0 | trueの場合にエフェクト音の再生で多重再生を抑制する

#### ○設定例１: UI表示キーの変更
以下の設定では、Shift+F12でウィンドウの開閉が可能になります。

~~~ ini
; 設定ファイル
[Config]
; ウィンドウ開閉キー
ToggleWindow=F12
; ウィンドウ開閉 修飾キー(alt, control, shiftを指定可能）
; 複数指定時も、ToggleWindowに加えて下記のいずれか一つが押されれば良い
ToggleWindowModifier=shift
~~~

