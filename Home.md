# 使い方

## 対応環境

今のところ開発・テストはUbuntu-22.04のみ。

* OpenCV: `sudo apt install libopencv-dev`
* Python: 3系
* Ruby: rbenvでインストールしたもの。`rbenv install 3.1.3`
* C++コンパイラ: g++ clang++など
* Make: `sudo apt install make`

## ビルド

```
$ make -C dummycv  # dummycv/libdummycv.soを生成
$ ./dev-tools/gen-headers-txt.rb > headers.txt
$ ./gen2rb.py      # autogen/以下にファイルを生成
$ ruby extconf.rb  # Makefileを生成
$ make             # cv2.soを生成
```

## テスト

```
$ ./test/bind-test1.rb
```

## サンプル実行

以下のファイルをopencvrディレクトリ直下に置く。

```ruby
#/usr/bin/env ruby
$:.unshift(__dir__)
require 'numo/narray'
require 'cv2'

img = Numo::UInt8.zeros(400, 600, 3)
CV2::putText(img, "Hello OpenCV Ruby", [100, 200], CV2::FONT_HERSHEY_PLAIN, 2, [255,255,0], 1, CV2::LINE_AA)
CV2::imwrite("out.jpg", img)
```

2行目の`$:.unshift(__dir__)`はRubyのライブラリパスの設定で、そのrubyファイルがあるディレクトリをパスに加えている（`cv2.so`がそのディレクトリにあるはず）。

実行すると`out.jpg`が生成され、横600縦400ピクセルで黒背景に水色で"Hello OpenCV Ruby"と書かれているはず。

## バインディング規則

Python版とだいたい同じ。

```c++
// C++
cv::Mat img = cv::imread("input.jpg", cv::IMREAD_COLOR);
```

```python
# Python
img = cv2.imead("input.jpg", cv2.IMREAD_COLOR)
```

```ruby
# Ruby
img = CV2::imread("input.jpg", CV2::IMREAD_COLOR)
```

* クラス名、メソッド名はC++, Pythonと同じ。
* C++でオプショナルになっている引数はRubyでも省略可能。
* オプショナルの引数はキーワード引数も使用可能。キーワードはC++の仮引数と同じ。
* 必須引数はキーワードにはできない。
* トップのモジュールは`CV2`、それ以外は1文字目を大文字にしたもの。
  * 例えばC++の`cv.xphoto.oilPainting()`はRubyでは`CV2::Xphoto::oilPainting()`。
* `cv::Mat`はNumo::NArrayになる。Python版においてnumpy.ndarrayが使われているのと同様。
* `cv::Size`, `cv::Point`, `cv::Rect`などは`Array`になる。 
  * 例えば`cv::Size`は数値2つを持つ`Array`、`cv::Rect`は数値4つを持つ`Array`。
* 引数が出力に使われる場合（引数が非const参照など）、結果は戻り値として返る。

OpenCVのAPIは[公式サイト](http://d.hatena.ne.jp/keyword/API) を参照。Ruby版はPython版とほぼ同じ。例えば以下の`cv::clipLine()`は、C++では3つの引数`imgSize`, `pt1`, `pt2`を受け取り`bool`を返すが、`pt1`, `pt2`は非const参照で出力にも使われる。そのためPython/Rubyでは戻り値が3つになる。

![api-sample1](https://user-images.githubusercontent.com/12276122/227715848-446d9ba4-25e2-4bd3-b785-9a9e626f8900.png)

# やること・検討事項

## 雑多なTodo

* TRACE_PRINTFの改善
* Rubyコードにrequire 'numo/narray'が必要なのを修正
* float, int32などの型に対応
* メモリリークのチェック
* -Wallをつけて警告をなくす
* READMEのMatrix libraryの項目をアップデート
* READMEその他修正

## 行列ライブラリ

Python APIでは`cv::Mat`の代わりにnumpyの`ndarray`が使われている。例えば`imread`の戻り値は、C++では`cv::Mat`だが、Pythonでは`ndarray`になっている。

`cv::Mat`は内部で`new`を使ってメモリを確保するが、メモリ確保の関数をセットすることも可能。Python APIはこれを利用してカスタムアロケータを使っている。このカスタムアロケータは`PyArray_SimpleNew`で`ndarray`インスタンスを確保し、それを`cv::Mat`インスタンスにセットしている。

同様のことがnumo-narrayで可能か、あるいはそもそもやる意味があるか。

## ビルドとheaders.txt

Python APIはC++ヘッダをパースして関数名・引数などの情報を取得している。パースするヘッダの一覧は`headers.txt`というファイルにあり、これはcmake実行時に生成される。`headers.txt`のヘッダはサポートされているモジュール（ビルドオプションによって変わる）によって異なり、また、いくつかのパース不要なヘッダが除外されている。そのため、インストールされるヘッダのリストとは一致しない。


