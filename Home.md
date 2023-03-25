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

2行目の`$:unshift(__dir__)`はRubyのライブラリパスの設定で、そのrubyファイルがあるディレクトリをパスに加えている（`cv2.so`がそのディレクトリにあるはず）。

実行すると`out.jpg`が生成され、横600縦400ピクセルで黒背景に水色で"Hello OpenCV Ruby"と書かれているはず。

## バインディング規則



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


