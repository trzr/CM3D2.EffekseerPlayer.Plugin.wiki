### ◇Config/EffekseerPlayerPlugin.ini

iniファイルの項目を以下に示す。  
**すべて[Config]セクション** とする。

| キー                 |型      |デフォルト   | 版 |説明            
|:---------------------|:-----:|:---------:|:---:|:----------------
|ToggleWindow          |KeyCode| F12       | - |メニュー表示キー
|ToggleWindowModifier  |string | -         | - | メニュー表示キーの修飾キー(alt, control, shiftを指定可能)<br> (カンマ区切りで複数指定可)<br> 指定キーのいずれか一つで判定
|PlayStopKeyCode       |string| null       | 0.2.0 | すべてのエフェクトを停止するキー. カンマ区切りで複数キーを指定
|PlayStopKeyCodeVR     |string| null       | 0.2.0 | すべてのエフェクトを停止するキー. VRモードの場合にのみ有効
|efkDir                |string | --        | - | efkディレクトリ<br>指定パスが存在しない場合はUnityInjector\Config\efkを使用
|SliderMaxLocation     | float |  2        | - | 位置をするスライダーの最大値
|SliderMaxScale        | float |  10       | - | スケールを指定するスライダーの最大値
|SliderMaxSpeed        | float |  10       | 0.1.0 | 再生速度を指定するスライダーの最大値
|SSWithoutUI 　　　　　　　　| bool  |  false    | 0.1.0 | スクリーンショット撮影時にUIを消すか
|WindowSizeRate        | float |   0       | - | 解像度のレート:1で等倍. 0以下で解像度に合わせて自動算出(まだ微妙)
|effectInstances       | int  | 1600       | - | エフェクトインスタンスの最大数
|maxSquares            | int  | 8192       | - | 描画できる四角形の最大数
|soundInstances        | int  |   16       | - | サウンドインスタンスの最大数
|isRightHandled<br>CoordinateSystem| bool | false | - | エフェクトの座標系(trueなら1.3以前と同じように読み込まれる)
|enableDistortion       | bool |  true      | - | 歪みエフェクトを有効にする(falseにすると描画処理が軽くなる)
|suppressMultiplePlaySound | bool | false   | 0.1.0 | trueの場合にエフェクト音の再生で多重再生を抑制する

#### ○設定例１: UI表示キーの変更
以下の設定では、Shift+F12でウィンドウの開閉が可能になる。

~~~ ini
; 設定ファイル
[Config]
; ウィンドウ開閉キー
ToggleWindow=F12
; ウィンドウ開閉 修飾キー(alt, control, shiftを指定可能）
; 複数指定時も、ToggleWindowに加えて下記のいずれか一つが押されれば良い
ToggleWindowModifier=shift
~~~

#### ○設定例2: 停止キーの設定
PlayStopKeyCodeは、GUI操作無しでエフェクトを停止するキーコードである。  
カンマ区切りで複数のキーを指定可能であるが、  
複数指定した場合は、すべてのキーを同時に押下した場合にのみ動作する。  
指定可能なキーコードはUnityの標準[KeyCode][]の他、  
Shift,Alt,ControlなどのEventModifiers、  
OVRInput.RawButton(接頭辞としてovr_を付加すること)をサポートする。  
以下の設定では、Shift+F1でエフェクトを全停止するようになります。  

~~~ ini
; 設定ファイル
[Config]
; エフェクト全停止キー
PlayStopKeyCode=Shift,F1
~~~

OVRInputの指定キーコード文字列の例を以下に示す。

| キーコード           |説明            
|:------------------|:-------------
| ovr_A             | Oculus Touch A
| ovr_B             | Oculus Touch B
| ovr_X             | Oculus Touch X
| ovr_Y             | Oculus Touch Y
| ovr_Y             | Oculus Touch Y
| ovr_Start         | Oculus Touch Start(メニューボタン)
| ovr_Back          | Oculus Remote Back, 他
| ovr_LIndexTrigger | Oculus Touch 左人差し指トリガー
| ovr_LHandTrigger  | Oculus Touch 左中指トリガー
| ovr_LThumbstick   | Oculus Touch 左アナログスティック
| ovr_LThumbstickUp | Oculus Touch 左アナログスティック上
| ovr_LThumbstickDown  | Oculus Touch 左アナログスティック下
| ovr_LThumbstickLeft  | Oculus Touch 左アナログスティック左
| ovr_LThumbstickRight | Oculus Touch 左アナログスティック右
| ovr_RIndexTrigger    | Oculus Touch 右人差し指トリガー
| ovr_RHandTrigger     | Oculus Touch 右中指トリガー
| ovr_RThumbstick      | Oculus Touch 右アナログスティック
| ovr_RThumbstickUp    | Oculus Touch 右アナログスティック上
| ovr_RThumbstickDown  | Oculus Touch 右アナログスティック下
| ovr_RThumbstickLeft  | Oculus Touch 右アナログスティック左
| ovr_RThumbstickRight | Oculus Touch 右アナログスティック右
| ovr_DpadUp           | Oculus Remote 上
| ovr_DpadDown          | Oculus Remote 下
| ovr_DpadLeft          | Oculus Remote 左
| ovr_DpadRight         | Oculus Remote 右


[KeyCode]:https://docs.unity3d.com/560/Documentation/ScriptReference/KeyCode.html
[KeyMap]:https://developer.oculus.com/documentation/unity/latest/concepts/unity-ovrinput/
