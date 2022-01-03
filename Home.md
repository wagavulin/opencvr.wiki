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


