#### ◆efkファイル
efkファイルは、[Effekseer][]を用いて作成したエフェクトのファイル形式です。  
[Effekseer][]で作成したエフェクトを、  
　　[ファイル]メニューから[出力]⇒[標準形式]  
を選択して出力することで.efkファイルが生成されます。  

efkファイルは、  
~~~
  UnityInjector/Config/efk/  
~~~

の直下と、その一段下のフォルダに配置しなければなりません。  
また、efkに設定された画像や音ファイルは、  
efkファイルの位置を基準とした相対パスで配置する必要があります。  

* 音ファイル  
Effekseerプロジェクト上でwavファイルを指定した場合、  
そのwavを配置すべきパスにoggファイル(拡張子のみ.oggに変更)を配置すれば読み込むことができます。  
(wavがない場合にoggを探すよう動作します)

#### ◆サンプルセット
[Effekseer]で提供されているエフェクト(CC-0ライセンス)の一部を.efkに変換したサンプルセットを[ロダ]に置いてあります。  
これ以外にも[Effekseer][]のサイトでは素晴らしいエフェクトが多数提供されていますので、  
ご興味のある方は、[公式サイト](https://effekseer.github.io/jp/contribute.html)にアクセスしてみてください。  
配布されているefkprojから.efk形式にエクスポートすることで、本プラグインから利用できるようになります。  


[Effekseer]:https://effekseer.github.io/jp/
[ロダ]:https://ux.getuploader.com/trzr_tool/