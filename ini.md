### ◇Config/EffekseerPlayerPlugin.ini

iniファイルの項目を以下に示します。  
**すべて[Config]セクション** となります。

| キー                 |型      |デフォルト | 版    | 説明
|:---------------------|:------:|:---------:|:-----:|:----------------
|ToggleWindow          |KeyCode | F12       | -     |メニュー表示キー
|ToggleWindowModifier  |string  | -         | -     | メニュー表示キーの修飾キー(alt, control, shiftを指定可能)<br> (カンマ区切りで複数指定可)<br> 指定キーのいずれか一つで判定
|PlayStopKeyCode       |string  | null      | 0.2.0 | すべてのエフェクトを停止するキー. カンマ区切りで複数キーを指定
|PlayStopKeyCodeVR     |string  | null      | 0.2.0 | すべてのエフェクトを停止するキー. VRモードの場合にのみ有効
|PlayPauseKeyCode      |string  | null      | 0.2.2 | すべてのエフェクトを一時停止/再開するキー. カンマ区切りで複数キーを指定
|PlayPauseKeyCodeVR    |string  | null      | 0.2.2 | すべてのエフェクトを一時停止/再開するキー. VRモードの場合にのみ有効
|efkDir                |string  | --        | -     | efkディレクトリ<br>指定パスが存在しない場合はUnityInjector\Config\efkを使用
|SliderMaxLocation     | float  |  2        | -     | 位置をするスライダーの最大値
|SliderMaxScale        | float  |  10       | -     | スケールを指定するスライダーの最大値
|SliderMaxSpeed        | float  |  10       | 0.1.0 | 再生速度を指定するスライダーの最大値
|SSWithoutUI 　　　　　| bool   |  false    | 0.1.0 | スクリーンショット撮影時にUIを消すか
|WindowSizeRate        | float  |   0       | -     | 解像度のレート:1で等倍. 0以下で解像度に合わせて自動算出(まだ微妙)
|effectInstances       | int    | 1600      | -     | エフェクトインスタンスの最大数
|maxSquares            | int    | 8192      | -     | 描画できる四角形の最大数
|soundInstances        | int    |   16      | -     | サウンドインスタンスの最大数
|isRightHandled<br>CoordinateSystem| bool | false | - | エフェクトの座標系(trueなら1.3以前と同じように読み込まれる)
|enableDistortion       | bool  | true      | -     | 歪みエフェクトを有効にする(falseにすると描画処理が軽くなる)
|suppressMultiplePlaySound | bool | false   | 0.1.0 | trueの場合にエフェクト音の再生で多重再生を抑制する
|EnableScenes          | string | -         | 0.2.0 | 有効化するシーン番号（カンマ区切り）
|DisableScenes         | string | -         | 0.2.0 | 無効化するシーン番号（カンマ区切り）
|EnableOHScenes        | string | -         | 0.2.0 | Chu-B版で有効化するシーン番号（カンマ区切り）
|DisableOHScenes       | string | -         | 0.2.0 | Chu-B版で無効化するシーン番号（カンマ区切り）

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

#### ○設定例２: エディット画面と撮影モードで動作しないようにする場合  

通常版・Chu-B版ともに設定した例 (シーン番号はACCexの[wiki](https://github.com/trzr/CM3D2.AlwaysColorChangeEx.Plugin/wiki/Scene)を参照)  

~~~ ini
; 設定ファイル
[Config]
; 強制的に無効化するシーン番号
DisableScenes=5,27
; 強制的に無効化するシーン番号(ChuB版)
DisableOHScenes=4,21
~~~

#### ○設定例3: 停止キーの設定
PlayStopKeyCode/PlayStopKeyCodeVRは、GUI操作無しでエフェクトを停止するキーコードです。  
カンマ区切りで複数のキーを指定可能ですが、  
複数指定した場合は、すべてのキーを同時に押下した場合にのみ動作します。  
指定可能なキーコードはUnityの標準[KeyCode][]の他、  
Shift,Alt,ControlなどのEventModifiers、  
OVRInput.RawButton(接頭辞としてovr_を付加すること)をサポートします。  
※ また、エディット画面のお試しで再生しているエフェクトは**操作対象外**となります。  
以下の設定では、Shift+F1でエフェクトを全停止するようになります。  


~~~ ini
; 設定ファイル
[Config]
; エフェクト全停止用キー
PlayStopKeyCode=Shift,F1
~~~

#### ○設定例4: 一時停止キーの設定
PlayPauseKeyCode/PlayPauseKeyCodeVRは、GUI操作無しでエフェクトを一時停止、または一時停止から復帰するキーコードです。  
キーの指定方法は停止キーと同様です。  
最初に押した時は一時停止となり、次押したら再開となります。  
※ また、エディット画面のお試しで再生しているエフェクトは**操作対象外**となります。  
以下の設定では、Shift+F2でエフェクトを一時停止/再開するようになります。  


~~~ ini
; 設定ファイル
[Config]
; エフェクト一時停止/再開用キー
PlayPauseKeyCode=Shift,F2
~~~

OVRInput.RawButtonのキーコード(本iniファイル指定用文字列)と対応表を以下に示します。　　

| iniに指定する文字列  | Oculus                     |
|:---------------------|:---------------------------|
| ovr_A                | Touch A                    |
| ovr_B                | Touch B                    | 
| ovr_X                | Touch X                    | 
| ovr_Y                | Touch Y                    | 
| ovr_LIndexTrigger    | Touch 左人差し指トリガー   |
| ovr_LHandTrigger     | Touch 左中指トリガー       |
| ovr_LThumbstick      | Touch 左アナログスティック |
| ovr_LThumbstickUp    | Touch 左アナログスティック上 |
| ovr_LThumbstickDown  | Touch 左アナログスティック下 |
| ovr_LThumbstickLeft  | Touch 左アナログスティック左 |
| ovr_LThumbstickRight | Touch 左アナログスティック右 |
| ovr_RIndexTrigger    | Touch 右人差し指トリガー   |
| ovr_RHandTrigger     | Touch 右中指トリガー       |
| ovr_RThumbstick      | Touch 右アナログスティック | 
| ovr_RThumbstickUp    | Touch 右アナログスティック上 |
| ovr_RThumbstickDown  | Touch 右アナログスティック下 |
| ovr_RThumbstickLeft  | Touch 右アナログスティック左 |
| ovr_RThumbstickRight | Touch 右アナログスティック右 |
| ovr_Start            | Touch Start(メニューボタン)/Remote Start |
| ovr_Back             | Remote Back                |
| ovr_DpadUp           | Remote 上                  |
| ovr_DpadDown         | Remote 下                  |
| ovr_DpadLeft         | Remote 左                  |
| ovr_DpadRight        | Remote 右                  |

コントローラとキーコードの対応は以下を参考に。<br>　　
<a href="https://developer.oculus.com/documentation/unity/latest/concepts/unity-ovrinput/">
<img src="https://scontent-nrt1-1.xx.fbcdn.net/v/t39.2365-6/18405853_1107404429366026_8436714210695577600_n.png?_nc_cat=0&oh=2df209968c08d832d077a49241cbc2af&oe=5B926FC0" height="240" alt="Oculus Remote">
</a>

<a href="https://developer.oculus.com/documentation/unity/latest/concepts/unity-ovrinput/">
<img src="https://scontent-nrt1-1.xx.fbcdn.net/v/t39.2365-6/18316360_1107404456032690_2343950540339150848_n.png?_nc_cat=0&oh=32a9a0c0e8452c6754ab532d70a723e5&oe=5B953FFE", height="240" alt="Oculus Touch" >
</a>

<br>  

**HTC VIVE**は、現在未対応。　　次版以降対応するかも？  
<!--

| iniに指定する文字列     | VIVE                       |
|:---------------------|:---------------------------|
| vive_LTrigger        | 左人指し指トリガー             |
| vive_LTouchpad       | 左タッチパッド(Trackpad)       | 
| vive_LMenu           | 左メニューボタン               | 
| vive_LGrip           | 左グリップボダン               | 
| vive_RTrigger        | 右人指し指トリガー             |
| vive_RTouchpad       | 右タッチパッド(Trackpad)       | 
| vive_RMenu           | 右メニューボタン               | 
| vive_RGrip           | 右グリップボダン               | 
| ovr_Start            | Touch Start(メニューボタン)/Remote Start |
| ovr_Back             | Remote Back                |
| ovr_DpadUp           | Remote 上                  |
| ovr_DpadDown         | Remote 下                  |
| ovr_DpadLeft         | Remote 左                  |
| ovr_DpadRight        | Remote 右                  |
 Left Controller Menu Button
 Left Controller Trackpad
 Left Controller Trigger
 Left Controller Grip Button
 Right Controller Menu Button
　Right Controller Trackpad
 Right Controller Trigger
　Right Controller Grip Button
-->

[OculusController]:https://developer.oculus.com/documentation/unity/latest/concepts/unity-ovrinput/
[OVRController]:https://docs.unity3d.com/Manual/OpenVRControllers.html
[KeyCode]:https://docs.unity3d.com/560/Documentation/ScriptReference/KeyCode.html
[KeyMap]:https://developer.oculus.com/documentation/unity/latest/concepts/unity-ovrinput/
