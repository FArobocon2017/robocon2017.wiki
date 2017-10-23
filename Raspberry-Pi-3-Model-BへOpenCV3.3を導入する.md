## 環境
* Raspberry Pi 3 Model B
* 2017-07-05-raspbian-jessie
* Kernel 4.9.35-v7+

## 流れ
* パッケージを更新する。
* gitとCmakeをインストールする。
* 依存ファイルをインストールする。
* OpenCVソースをダウンロードする。
* Cmakeを使って自分の環境に合ったソースを生成する。
* ソースをビルドする。
* ビルド結果を反映する。

## パッケージの更新
```
sudo apt-get update
sudo apt-get upgrade
```

## gitとCmakeのインストール
```
sudo apt-get install git
sudo apt-get install cmake
```

## 依存ファイルのインストール
OpenCVのビルドに必要なライブラリなどをインストールする。  
まず、root権限で/etc/apt/sources.listの以下の行のコメントを外して保存。
```
deb-src http://～～～
```
変更後、パッケージを更新する。
```
sudo apt-get update
```
以下のコマンドで必要な依存パッケージを入手する。
```
sudo apt-get install build-essential pkg-config
sudo apt-get build-dep opencv
sudo apt-get install libjpeg-dev libtiff5-dev libjasper-dev libpng12-dev
sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
sudo apt-get install libxvidcore-dev libx264-dev
sudo apt-get install libgtk2.0-dev
sudo apt-get install libatlas-base-dev gfortran
sudo apt-get install libprotobuf-dev protobuf-compiler
sudo apt-get install -y libatlas-base-dev gfortran libeigen3-dev
```

## OpenCVソースコードのダウンロード
```
cd ~
git clone https://github.com/Itseez/opencv.git
git clone https://github.com/Itseez/opencv_contrib.git
```

## Cmakeを使って自分の環境に合ったソースを生成
~/opencv/CMakeLists.txtを編集して，先頭に以下を追加する。
```
set(CMAKE_CXX_FLAGS "-D_FORCE_INLINES ${CMAKE_CXX_FLAGS}")
```
CMakeを使用してビルドを設定する。
```
cd ~/opencv
mkdir build
cd build
cmake -D CMAKE_BUILD_TYPE=RELEASE \
 -D CMAKE_INSTALL_PREFIX=/usr/local \
 -D INSTALL_PYTHON_EXAMPLES=ON \
 -D WITH_CUBLAS=ON \
 -D WITH_TBB=ON \
 -D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib/modules \
 -D BUILD_EXAMPLES=ON ..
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