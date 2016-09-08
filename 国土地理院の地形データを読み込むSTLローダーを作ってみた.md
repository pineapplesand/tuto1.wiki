## 国土地理院の地形データを読み込むSTLローダーを作ってみた 
## modo 701 SP4

Ｍａｘの方でＳＴＬファイル（テキスト形式）の読み込みをやってみたので今度はｍｏｄｏの方でもやってみた。下の画像は得られた形状に衛星写真を貼ってみたもの。

![](http://livedoor.blogimg.jp/take_z_ultima/imgs/5/6/5677fc45.jpg)

地形データのダウンロード方法については昨日のブログを見てね。

残念ながらｍｏｄｏのスクリプトは大量にコマンド発行させるとＵＮＤＯとかの関係なのか速度が落ちる。単純にｍａｘで作ったスクリプトを移植しても速度的に厳しいので、今回はＳＤＫを使ってプラグインの形にしてみた。

そこで困ったのがｍｏｄｏが６４ｂｉｔ版になったこと。確かＶＣ＋＋Ｅｘｐｒｅｓｓはプロフェッショナルバージョン買わないと６４ｂｉｔのビルドは無理だったような・・・。

なんとかならないかと思って検索してみたらＶＣ＋＋２０１０Ｅｘｐｒｅｓｓでも出来るようになったみたいでメデタシメデタシ。詳しくは「ＶＣ＋＋　６４ｂｉｔ」とかで検索すればすぐわかると思うよ。

でもって以下がＳＴＬローダーのコードだ。

    #pragma warning(disable: 4786)

    #include <lxu_scene.hpp>
    #include <lxidef.h>
    #include <cstdio>
    #include <string>
    #include <list>
    #include <map>

    using namespace std;

    class CGEOParser : public CLxLineParser
    {
    　public:
    　virtual bool lp_StripWhite () { return true; }
    　virtual bool lp_SkipBlank () { return true; }
    };

    class CSTLLoader : public CLxSceneLoader, public CGEOParser
    {
    　public:
    　　virtual CLxFileParser * sl_Parser () { return this; }

    　　virtual bool sl_Recognize ();
    　　virtual bool sl_ParseInit ();
    　　virtual bool sl_ParseDone ();
    　　virtual bool sl_Parse (LxResult *);

    　　static LXtTagInfoDesc descInfo[];
    };

    LXtTagInfoDesc CSTLLoader::descInfo[] = {
    　{ LXsLOD_CLASSLIST, LXa_SCENE },
    　{ LXsLOD_DOSPATTERN, "*.stl" },
    　{ LXsSRV_USERNAME, "STL"},
    　{ 0 }
    };

    　bool
    CSTLLoader::sl_Recognize ()
    {
    　string headder;
    　if (!lp_ReadLine ()) return false;
    　PullNonWhite (headder);
    　return (headder == "solid");
    }

    　bool
    CSTLLoader::sl_ParseInit ()
    {
    　scene_build.AddMesh ();
    　return lp_ReadLine ();
    }

    　bool
    CSTLLoader::sl_Parse (LxResult *error)
    {
    　string strTag;
    　double x, y, z;
    　int vptr=0;

    　while(lp_ReadLine ()) {
    　　PullNonWhite (strTag);
    　　if ( strTag == "outer" ) {
    　　　for (int i = 0; i < 3; i++) {
    　　　　if (!lp_ReadLine ())
    　　　　　return false;
    　　　　PullNonWhite (strTag);
    　　　　if (strTag != "vertex" ) return false;
    　　　　if (!PullNum (&x) || !PullNum (&y) || !PullNum (&z))
    　　　　　return false;

    　　　　scene_build.AddPoint (x, y, z);
    　　　}
    　　　scene_build.StartPoly (LXiPTYP_FACE);
    　　　for (int i = 0; i < 3; i++) {
    　　　　scene_build.AddVertex (vptr++);
    　　　}
    　　　scene_build.AddPolygon ();
    　　}
    　}
    　return false;
    }

    　bool
    CSTLLoader::sl_ParseDone ()
    {
    　return true;
    }

    　void
    initialize ()
    {
    　LXx_ADD_SERVER (Loader, CSTLLoader, "STL_Loader");
    }

これはＳＤＫのサンプルでついてくる「io_scene_geo」プロジェクトの「fmtgeo.cpp」を書き換えたものだ。「io_scene_geo」はメッシュを頂点座標と接続情報に分けてテキスト形式で入出力するためのプラグインで今回必要としている機能にかなり近い形をしている。ｍｏｄｏはＳＴＬのバイナリ出力機能は持っているので今回は読み込み機能だけを作ってみた。だからこのプログラムをビルドする時は「fmtgeo.cpp」をこのソースに置き換えてやればいいだけ。もちろん６４ｂｉｔとか３２ｂｉｔとかの設定は必要だし、出力ファイル名も変える必要がある（出力したあとで名前変えてもいいけどね）。

プラグインは「システム」メニューから「プラグイン追加」でプラグインファイルを指定すれば追加できる。

これで読み込み可能ファイルとして「ＳＴＬ （*.stl)」が出てくるので、

![](http://livedoor.blogimg.jp/take_z_ultima/imgs/9/5/95bda2bf.jpg)

ダウンロードしてきたファイルを開けばそのままＭｅｓｈオブジェクトとして地形が生成される。

![](http://livedoor.blogimg.jp/take_z_ultima/imgs/8/8/8853fcfe-s.jpg)

プログラムについてちょっと書いておくと、このプログラムで記述されている主なものは以下の通りだ。

    initialize ()
    class CSTLLoader
    　virtual bool sl_Recognize ();
    　virtual bool sl_ParseInit ();
    　virtual bool sl_ParseDone ();
    　virtual bool sl_Parse (LxResult *);
    　static LXtTagInfoDesc descInfo[];

「initialize」はこのプラグインの初期化ファンクションで、ｍｏｄｏから呼び出されてファイルを読み込むための「Loader」サーバーをｍｏｄｏにサーバー登録する。

    　void
    initialize ()
    {
    　LXx_ADD_SERVER (Loader, CSTLLoader, "STL_Loader");
    }

どんなファイル形式を読み込むかについては「descInfo」に記述する。

    LXtTagInfoDesc CSTLLoader::descInfo[] = {
    　{ LXsLOD_CLASSLIST, LXa_SCENE },
    　{ LXsLOD_DOSPATTERN, "*.stl" },
    　{ LXsSRV_USERNAME, "STL"},
    　{ 0 }
    };

ここに記述された「＊．ｓｔｌ」がファイルリクエスタで表示されるファイルのフィルターになる。

ファイルの読み込みは４段階あって、

    Recognize　ファイルチェック
    ParseInit　　初期化処理
    Parse　　　　読み込み
    ParseDone　終了処理

の順で実行される。

Recognizeはファイルが読み込めるものなのかをチェックするもので、「ｔｒｕｅ」が返ればそのファイルは読み込めることになり、「false」なら読み込めないからそこで作業は終了だ。今回はアスキーコードのSTLのファイル形式では冒頭の部分が「soild 任意の文字列」となるのでそこをチェックしてみている。

    　bool
    CSTLLoader::sl_Recognize ()
    {
    　string headder;
    　if (!lp_ReadLine ()) return false;
    　PullNonWhite (headder);
    　return (headder == "solid");
    }

「lp_ReadLine ()」で１行読み込んで、それが読み込めなきゃｆａｌｓｅを返す。

無事に読み込めたら次は「PullNonWhite」で読み込んだバッファの先頭から空白が出てくるまで文字を読んで「headder」に文字列を返す。それが「solid」だったらこのファイルは読み込めるものとして「ｔｒｕｅ」を返す。

読み込める事がわかったら「ParseInit」で読み込みの初期設定をする。ここでやっているのはシーンに新規にメッシュレイヤを１つ作って追加する事と、ファイルから１行読み込む事だ。「Recognize」での読み込みは一度リセットされてここでの「lp_ReadLine」は最初の行から始まるので最初の行を読み飛ばすための処置だ。「scene_build」は今定義している「CSTLLoader」の継承元の「CLxSceneLoader」のメンバで、「CLxSceneBuilder」のインスタンだ。

    　bool
    CSTLLoader::sl_ParseInit ()
    {
    　scene_build.AddMesh ();
    　return lp_ReadLine ();
    }

これは「lxu_scene.hpp」に定義されているのでユーティリティークラスだ。ソースのコメントには以下のように書いてある。

    Scene builder class is a service that allows building a scene using
    simple methods. New elements are given an index which can be used to select them and reference them.

定義されているメソッドを見るとアイテムの操作から頂点、ポリゴン、頂点マップやタグまでいろんな操作メソッドが揃っていて、原始的なレベルの操作は受け持ってくれるので、このラッパークラスから操作するとかなりいろんな事に気を使わなくても済みそうだ。

ここでも「ｆａｌｓｅ」を返すとロード失敗になり、「ｔｒｕｅ」を返すと次に進む。

次の「sl_Parse」が読み込みの本体で、これは「ｔｒｕｅ」を返している間は何度でもｍｏｄｏが呼び出し続ける仕様だ。だから全部ファイルを読み終えたら「false」を返す必要がある。こんな仕様だから引数に「error」なんて渡されてるんだろね。ここでは使ってないし調べてないけど、たぶん読み込みエラーした時はこの引数を書き換えてから「false」で戻れば「ｍｏｄｏ」側で正常終了したかどうか判別できる仕組みじゃないかな。

    　bool
    CSTLLoader::sl_Parse (LxResult *error)
    {
    　string strTag;
    　double x, y, z;
    　int vptr=0;

    　while(lp_ReadLine ()) {
    　　PullNonWhite (strTag);
    　　if ( strTag == "outer" ) {
    　　　for (int i = 0; i < 3; i++) {
    　　　　if (!lp_ReadLine ())
    　　　　　return false;
    　　　　PullNonWhite (strTag);
    　　　　if (strTag != "vertex" ) return false;
    　　　　if (!PullNum (&x) || !PullNum (&y) || !PullNum (&z))
    　　　　　return false;

    　　　　scene_build.AddPoint (x, y, z);
    　　　}
    　　　scene_build.StartPoly (LXiPTYP_FACE);
    　　　for (int i = 0; i < 3; i++) {
    　　　　scene_build.AddVertex (vptr++);
    　　　}
    　　　scene_build.AddPolygon ();
    　　}
    　}
    　return false;
    }

さて、テキスト形式のＳＴＬファイルはこんな形をしていて三角ポリゴンを１単位としてその法線ベクトルと３頂点の座標値がタグで囲まれて入っている。ポリゴンを定義するのに必要なのは３頂点の座標値で、「outer loop」のタグが出てきたら次の３行が頂点座標になっている。

    solid 任意のラベル
    　facet normal -0.79594645797122 0.60531728128711 0.0077604779652192
    　　outer loop
    　　　vertex 0 10.23 0
    　　　vertex 0 10.22 0.78
    　　　vertex 0.78 10.25 0
    　　endloop
    　endfacet

    　　　　　：

    　facet normal 0 -1 0
    　　outer loop
    　　　vertex 75 0 75
    　　　vertex 149.22 0 149.22
    　　　vertex 148.44 0 149.22
    　　endloop
    　endfacet
    endsolid

そこで「while(lp_ReadLine ())」でデータファイルを１行ごと読んで行って、この「outer loop」の行を探す。「lp_ReadLine ()」を実行すると、データファイルから１行がバッファに読み込まれる。そのバッファには専用のカーソルがあって、最初はバッファの１文字目を指している。その位置から次に空白文字が出てくるまでの区間の文字列を「string」オブジェクトとして切り出すのが「PullNonWhite (strTag)」の役目だ。切り出すとカーソルは後ろに送られる。だからもう一度「PullNonWhite 」を呼び出すと次の文字から切り出し始める。

    PullNonWhite (strTag);
    if ( strTag == "outer" ) {

「outer loop」の行に対して「PullNonWhite」をすると最初に出てくるのは「outer」だ。これは他の行には無いので識別にはこれで充分だ。

これで次の３行は座標値だとわかるので、１行読んでは座標値を取り出してポイントを追加するのを３回繰り返す。最初の「vertex」は読み飛ばして、次の３つの数値を「PullNum」で取り出す。これも空白で区切られた文字列をバッファから切り出す仕組みで、得られた文字列を数値として変換して渡された変数にセットする。こうして得られた３値は「AddPoint」によって最初に作ったメッシュレイヤに追加される。

    for (int i = 0; i < 3; i++) {
    　if (!lp_ReadLine ())
    　　return false;
    　PullNonWhite (strTag);
    　if (strTag != "vertex" ) return false;
    　　if (!PullNum (&x) || !PullNum (&y) || !PullNum (&z))
    　　　return false;

    　　　　scene_build.AddPoint (x, y, z);
    }

３つの頂点が作成出来たら今度はそれを繋ぎ合わせてポリゴンを作る。ポリゴンは「StartPoly」で開始して、「AddVertex」でポリゴンの頂点となる点の番号を設定して行って、「AddPolygon」でそれらを繋いだポリゴンをメッシュレイヤに追加するようだ。頂点の番号は「AddPoint」での追加順の通し番号だから単純に０から始めて「AddVertex」をやるたびに１ずつ増やしていけば済む。

    scene_build.StartPoly (LXiPTYP_FACE);
    for (int i = 0; i < 3; i++) {
    　scene_build.AddVertex (vptr++);
    }
    scene_build.AddPolygon ();

これでSTLファイルに含まれる全ポリゴンについて処理すれば、シーンに地形が構成されるって寸法だ。

もう呼び出さなくていいので「false」を返して終了だ。

そして締めくくりの「sl_ParseDone」は何もする事がないので「true」を返して終了だ。

    　bool
    CSTLLoader::sl_ParseDone ()
    {
    　return true;
    }

以上のように単に三角ポリゴン読み込んでは並べているだけなので、ポリゴンどうしはバラバラだ。くっつけたい場合は頂点の「結合（vert.merge）」してね。

ダウンロードはこちら

それではまた次回。