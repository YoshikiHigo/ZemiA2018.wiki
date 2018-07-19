**# 2018/7/19追記 GradleにPOIを追記したのでわざわざこんなことしなくても使えると思います。**



`[https://poi.apache.org/download.html](https://poi.apache.org/download.html)からpoi-bin-3.17-20170915.zipを選択して適当なサーバーからHTTPでDL`

`解凍してホームとかに「Java-lib\」とか適当なディレクトリを作って置いておく`

`eclipseから「ZemiA2018」を右クリック→一番下の「プロパティ」→「Javaのビルド・パス」から「ライブラリ」タブ`

`「外部jarの追加」からさっき置いておいたディレクトリに飛んで、"poi-bin-3.17-20170915\poi-3.17\"から「poi-3.17.jar」、「poi-ooxml-3.17.jar」、「poi-ooxml-schemas-3.17.jar」を選択して追加、あとそのディレクトリにある"lib\"から「commons-collections4-4.1.jar」を選択して追加、"ooxml-lib\"から「xmlbeans-2.6.0.jar」を選択して追加すれば6章と7章を統合したブランチsubMasterにあるOutExcel.javaはたぶん動きます（jarファイル選ぶのがめんどくさかったらそのへんにあるjarファイル全部選んでもいいと思います）`

`あとは追加したjar全部で左側の「＞」みたいな矢印ボタンからJavadocロケーションをダブルクリックしてさっきのディレクトリの"poi-bin-3.17-20170915\poi-3.17\docs\apidocs\"を追加しとけばあとのコーディングが楽になるかもしれないです`