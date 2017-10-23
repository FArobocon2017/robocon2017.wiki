## 環境
* Raspberry Pi 3 Model B
* 2017-07-05-raspbian-jessie
* Kernel 4.9.35-v7+

## パッケージの更新
```
sudo apt-get update
sudo apt-get upgrade
```
## 依存ファイルのインストール
まず、root権限で/etc/apt/sources.listの以下の行のコメントを外して保存。
```
deb-src http://～～～
```
変更後、パッケージを更新
```
sudo apt-get update
```
以下のコマンドで必要な依存パッケージを入手
```
sudo apt-get build-dep opencv
```

## OpenCVソースコードのダウンロード
```
sudo apt-get install git
cd ~
git clone https://github.com/Itseez/opencv.git
git clone https://github.com/Itseez/opencv_contrib.git
```

## Cmakeを使って自分の環境に合ったソースを生成
~/opencv/CMakeLists.txtを編集して，先頭に以下を追加
```
set(CMAKE_CXX_FLAGS "-D_FORCE_INLINES ${CMAKE_CXX_FLAGS}")
```
```
cd ~/opencv
mkdir build ; cd build
cmake -D WITH_CUBLAS=ON -D WITH_TBB=ON -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib/modules/ ..
```

## ソースをビルド
```
make -j2
```

## ビルド結果を反映
```
sudo make install
sudo ldconfig
```

## 使用方法


## 参考
https://tomosoft.jp/design/?p=7476  
http://a244.hateblo.jp/entry/2016/10/18/053000  
http://shibafu3.hatenablog.com/entry/2017/03/28/164125  
https://qiita.com/schwalbe1996/items/cfa9fde7ea2b825e4e6b  