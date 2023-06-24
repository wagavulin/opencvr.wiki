OpenCVのヘッダには各種言語バインディング用のマクロが使われています。これらのマクロの付いたヘッダを`hdr_parser.py`で読み込むとクラス・enum・関数の情報を抽出することができます。Pythonバインディングはこれを使って自動生成されておりopencvrも同様にしているのですが、出力結果の詳細が分かっていないとバインディングコードの生成スクリプトは書けません。以下使ってみて分かったことのメモです。パーサのコードを読んだわけではないので間違っているかもしれません。

## 基本

`hdr_paser.py`には`CppHeaderParser`クラスが定義されており、その`parse()`メソッドでヘッダを解析します。

## メソッド

```cpp
/** Comment */
CV_EXPORTS_W int test1(char a, short b=0);
```

上の宣言に対する結果は以下のようにリストのツリー構造になります。

```
[
  "test1",     # [0]: 関数名
  "int",       # [1]: 戻り値型1
  [],          # [2]: 関数追加情報
  [　          # [3]: 引数情報のリスト
    [
      "char",  # [3][n][0]: 引数型
      "a",     # [3][n][1]: 仮引数名
      "",      # [3][n][2]: デフォルト値
      []       # [3][n][3]: 引数追加情報
    ],
    [
      "short",
      "b",
      "0",
      []
    ]
  ],
  "int",       # [4]: 戻り値型2
  "Comment"    # [5]: Doxygenコメント
]
```

上記のとおり関数名、戻り値型、引数などの情報があるのが分かると思います。関数追加情報、引数追加情報、戻り値型が2つある点については後で説明します。

## 参照・ポインタ・constなど

次は以下の関数を解析結果です。

```cpp
CV_EXPORTS_W const ClassA& test2(int a, CV_OUT int& b, CV_IN_OUT int& c, CV_OUT int* d,
                                 CV_IN_OUT int* e, const ClassA* f, ClassA&& g);
```

```
['test2',
 'ClassA',
 [],
 [['int', 'a', '', []],
  ['int', 'b', '', ['/O', '/Ref']],
  ['int', 'c', '', ['/IO', '/Ref']],
  ['int*', 'd', '', ['/O']],
  ['int*', 'e', '', ['/IO']],
  ['ClassA*', 'f', '', ['/C']],
  ['ClassA', 'g', '', ['/RRef']]],
 'ClassA',
 '']
```

引数追加情報のところに色々追加されています。

* `/O`: 出力用引数。`CV_OUT`に対応。
* `/IO`: 入出力用引数。`CV_IN_OUT`に対応。
* `/Ref`: （左辺値）参照。
* `/RRef`: 右辺値参照。
* `/C`: const。

`CV_OUT`や`CV_IN_OUT`によって引数が出力用か入出力用かが分かるようになっています。Python/Rubyは多値を返せるのでより自然な形に直してバインドします。例えば以下の関数を考えます。

```cpp
CV_EXPORTS_W int func1(int a, CV_IN_OUT int& b, CV_OUT int& c);
```

これをRubyにバインドする場合は `func1(a, b) #=> (ret, new_b, c)` という形にします。`b`は入出力両方に使われるので`new_b`を戻り値の1つとして返します。`c`は出力専用なので引数として渡す必要はなく戻り値にします。よって戻り値はfunc1本来の戻り値と合わせて3つになります。

その他以下2つポイントがあります。

* ポインタに関しては追加情報には現れない。単に型が`int*`のようになるだけ。
* 戻り値についてはconstかどうかの情報はない（OpenCVにconst参照を返す関数は多分ないと思います）。

## 名前空間

OpenCVのAPIは名前空間が使われているので当然その対応もされています。しかし規則は結構複雑です。まずは以下の宣言を解析させてみます。関数`test3()`、`test4()`、`test5()`いずれも引数・戻り値は`C1`型ですが、書き方を変えています。

```cpp
namespace cv {
namespace Ns1 {
class C1 {};
CV_EXPORTS_W C1 test3(C1 a);
CV_EXPORTS_W cv::Ns1::C1 test4(cv::Ns1::C1 a);
CV_EXPORTS_W ::cv::Ns1::C1 test5(::cv::Ns1::C1 a);
}}
```

結果は以下のようになります。

```
['cv.Ns1.test3',
 'C1',
 [],
 [['C1',
   'a',
   '',
   []]],
 'C1',
 '']
['cv.Ns1.test4',
 'Ns1_C1',
 [],
 [['Ns1_C1',
   'a',
   '',
   []]],
 'cv::Ns1::C1',
 '']
['cv.Ns1.test5',
 '_Ns1_C1',
 [],
 [['_Ns1_C1',
   'a',
   '',
   []]],
 '::cv::Ns1::C1',
 '']
 ```

ここから以下のことが分かります。上で説明したとおり戻り値型は2箇所に現れます。

* 関数名
  * グローバル名前空間から始まり、ドット繋ぎである (`cv.NS1.test3`など)
* 引数
  * `_`繋ぎである
  * 型名が修飾されていない場合、解析結果にも名前空間は付かない (test3の`C1`)
  * 型名が修飾されている場合、`cv`は省略される (test4の`Ns1_C1`, test5の`_Ns1_C1`)
  * `::`から始まる場合は`_`から始まる (test5の`_Ns1_C1`)
* 戻り値型1
  * 引数と同じ規則
* 戻り値型2
  * 宣言されたとおりになる

自動生成コードを書くときは、ドット繋ぎか`_`繋ぎか、`cv`があるかどうかなどに注意して書く必要があります。

## 列挙型

C++の列挙型には以下のような種類があります。

* scoped enumかunscoped enumか
* 名前があるか（ただしscoped enumは無名にはできない）
* クラスに属するか

これらを踏まえてまずはクラスに属さない列挙型を見てみます。

```cpp
namespace cv {
namespace Ns1 {
enum MyEnum1 { AAA, BBB };
enum class MyEnum2 { CCC=10, DDD=20 };
enum { EEE, FFF };
CV_EXPORTS_W MyEnum1 test6(MyEnum1 a);
}}
```

```
['enum cv.Ns1.MyEnum1',                         # [0]: 列挙型名
 '',                                            # [1]: 未使用
 [],                                            # [2]: 未使用
 [                                              # [3]: 列挙子の情報
  ['const cv.Ns1.AAA', '0', [], [], None, ''],  # [3][n][m]: 順に列挙子名、列挙値。残りは未使用
  ['const cv.Ns1.BBB', '1', [], [], None, '']
 ],
 None,                                          # [4]: 未使用
 ''],                                           # [5]: 未使用
['enum class cv.Ns1.MyEnum2',
 '',
 [],
 [
  ['const cv.Ns1.MyEnum2.CCC', '10', [], [], None, ''],
  ['const cv.Ns1.MyEnum2.DDD', '20', [], [], None, '']
 ],
 None,
 ''],
['enum cv.Ns1.<unnamed>',
 '',
 [],
 [
  ['const cv.Ns1.EEE', '0', [], [], None, ''],
  ['const cv.Ns1.FFF', '1', [], [], None, '']
 ],
 None,
 ''],
```

クラス内で定義された場合は以下のようになります。名前の途中にクラス名が入ること以外、上と同様です。

```cpp
namespace cv {
namespace Ns1 {
class CV_EXPORTS_W C2 {
public:
    enum class MyEnum3 { GGG, HHH };
};
}}
```

```
['enum class cv.Ns1.C2.MyEnum3',
  '',
  [],
  [['const cv.Ns1.C2.MyEnum3.GGG', '0', [], [], None, ''],
   ['const cv.Ns1.C2.MyEnum3.HHH', '1', [], [], None, '']],
  None,
  '']
```

以下まとめと補足。

* 列挙型名は`enum 名前`で、`cv`を含むドット繋ぎ
* 列挙子名は`const 名前`で、`cv`を含むドット繋ぎ
* scoped enumの列挙子名は`名前空間.クラス名.列挙子名`になる
* 無名の場合は`<unnamed>`になる
* クラス内で定義された場合は名前の途中にクラス名が入る
* `CV_EXPORTS_W`を付けなくても対象になる
* Doxygenコメントは出力されない
* underlying typeの指定には対応しておらず、指定されているとエラーになる（OpenCVでは指定されていることはないはず）

## Todo

以下について書く

* static関数
* クラス
* 仮想関数
* `CV_WRAP_AS`
