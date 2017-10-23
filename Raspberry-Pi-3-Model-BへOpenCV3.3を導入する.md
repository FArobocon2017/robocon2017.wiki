## 環境
* Raspberry Pi 3 Model B
* 2017-07-05-raspbian-jessie
* Kernel 4.9.35-v7+

## パッケージの更新
'''
sudo apt-get update
sudo apt-get update
'''
## 依存ファイルのインストール

## OpenCVソースコードのダウンロード

## Cmakeを使って自分の環境に合ったソースを生成

## ソースをビルド
make -j2

## ビルド結果を反映
sudo make install
sudo ldconfig

## 使用方法

## 参考
https://tomosoft.jp/design/?p=7476  
http://a244.hateblo.jp/entry/2016/10/18/053000  
http://shibafu3.hatenablog.com/entry/2017/03/28/164125  
https://qiita.com/schwalbe1996/items/cfa9fde7ea2b825e4e6b  